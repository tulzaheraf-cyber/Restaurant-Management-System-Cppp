# Restaurant-Management-System-Cppp
Menu-driven C++ console restaurant ordering and billing app with case-insensitive search, order updates, tiered discounts (5%/10%), 5% tax, and input validation. Built by Fatima Tul Zahera (BSIT 1B, Bahria Univ. E-8).
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// Function declarations
void displayMenu(string items[], double prices[], const int SIZE);
void searchItem(string items[], double prices[], const int SIZE);
void placeOrder(string items[], double prices[], int quantities[], const int SIZE);
void updateOrder(string items[], double prices[], int quantities[], const int SIZE);
void removeItem(string items[], int quantities[], const int SIZE);
void generateBill(string items[], double prices[], int quantities[], const int SIZE,
string customerName, int tableNumber);

int main()
{
// Restaurant Menu
string items[] =
{
"Burger",
"Pizza",
"Chicken Biryani",
"French Fries",
"Sandwich",
"Pasta",
"Cold Drink",
"Tea"
};

double prices[] =
{
450,
1200,
350,
250,
400,
650,
150,
120
};

const int SIZE = 8;

// Stores quantity of each item
int quantities[SIZE] = {0};

string customerName;
int tableNumber;
int choice;

cout << "=============================================\n";
cout << " RESTAURANT MANAGEMENT SYSTEM\n";
cout << "=============================================\n";

cout << "\nEnter customer name: ";
getline(cin, customerName);

cout << "Enter table number: ";
cin >> tableNumber;

// Main menu
do
{
cout << "\n=============================================\n";
cout << " MAIN MENU\n";
cout << "=============================================\n";

cout << "1. Display Restaurant Menu\n";
cout << "2. Place New Order\n";
cout << "3. Search Food Item\n";
cout << "4. Update Order Quantity\n";
cout << "5. Remove Item From Order\n";
cout << "6. Generate Bill\n";
cout << "7. Exit\n";

cout << "=============================================\n";
cout << "Enter your choice: ";
cin >> choice;

switch (choice)
{
case 1:
displayMenu(items, prices, SIZE);
break;

case 2:
placeOrder(items, prices, quantities, SIZE);
break;

case 3:
searchItem(items, prices, SIZE);
break;

case 4:
updateOrder(items, prices, quantities, SIZE);
break;

case 5:
removeItem(items, quantities, SIZE);
break;

case 6:
generateBill(items, prices, quantities, SIZE,
customerName, tableNumber);
break;

case 7:
cout << "\nThank you for using Restaurant Management System!\n";
cout << "Have a nice day!\n";
break;

default:
cout << "\nInvalid choice! Please try again.\n";
}

} while (choice != 7);

return 0;
}


// Function to display restaurant menu
void displayMenu(string items[], double prices[], const int SIZE)
{
cout << "\n=============================================\n";
cout << " RESTAURANT MENU\n";
cout << "=============================================\n";

cout << left
<< setw(5) << "No."
<< setw(25) << "Item"
<< setw(10) << "Price"
<< endl;

cout << "---------------------------------------------\n";

for (int i = 0; i < SIZE; i++)
{
cout << left
<< setw(5) << i + 1
<< setw(25) << items[i]
<< "Rs. " << prices[i]
<< endl;
}

cout << "=============================================\n";
}


// Function to search for a food item
void searchItem(string items[], double prices[], const int SIZE)
{
string searchName;
bool found = false;

cout << "\nEnter food item to search: ";
cin.ignore();
getline(cin, searchName);

for (int i = 0; i < SIZE; i++)
{
if (items[i] == searchName)
{
cout << "\nItem Found!\n";
cout << "Food Item: " << items[i] << endl;
cout << "Price: Rs. " << prices[i] << endl;

found = true;
break;
}
}

if (!found)
{
cout << "\nFood item not found!\n";
}
}


// Function to place a new order
void placeOrder(string items[], double prices[],
int quantities[], const int SIZE)
{
int itemNumber;
int quantity;
char orderMore;

do
{
displayMenu(items, prices, SIZE);

cout << "\nEnter item number: ";
cin >> itemNumber;

if (itemNumber < 1 || itemNumber > SIZE)
{
cout << "Invalid item number!\n";
continue;
}

cout << "Enter quantity: ";
cin >> quantity;

if (quantity <= 0)
{
cout << "Invalid quantity!\n";
continue;
}

quantities[itemNumber - 1] += quantity;

cout << "\n"
<< quantity << " x "
<< items[itemNumber - 1]
<< " added to the order.\n";

cout << "\nDo you want to order another item? (y/n): ";
cin >> orderMore;

} while (orderMore == 'y' || orderMore == 'Y');
}


// Function to update quantity of an ordered item
void updateOrder(string items[], double prices[],
int quantities[], const int SIZE)
{
int itemNumber;
int newQuantity;

cout << "\n=============================================\n";
cout << " UPDATE ORDER\n";
cout << "=============================================\n";

bool hasOrder = false;

for (int i = 0; i < SIZE; i++)
{
if (quantities[i] > 0)
{
cout << i + 1 << ". "
<< items[i]
<< " | Quantity: "
<< quantities[i]
<< endl;

hasOrder = true;
}
}

if (!hasOrder)
{
cout << "No items have been ordered yet.\n";
return;
}

cout << "\nEnter item number to update: ";
cin >> itemNumber;

if (itemNumber < 1 || itemNumber > SIZE ||
quantities[itemNumber - 1] == 0)
{
cout << "Item is not in the current order.\n";
return;
}

cout << "Enter new quantity: ";
cin >> newQuantity;

if (newQuantity <= 0)
{
cout << "Invalid quantity!\n";
return;
}

quantities[itemNumber - 1] = newQuantity;

cout << "\nOrder updated successfully!\n";
cout << items[itemNumber - 1]
<< " quantity is now "
<< newQuantity << ".\n";
}


// Function to remove an item from order
void removeItem(string items[], int quantities[], const int SIZE)
{
int itemNumber;

cout << "\n=============================================\n";
cout << " REMOVE ORDER ITEM\n";
cout << "=============================================\n";

bool hasOrder = false;

for (int i = 0; i < SIZE; i++)
{
if (quantities[i] > 0)
{
cout << i + 1 << ". "
<< items[i]
<< " | Quantity: "
<< quantities[i]
<< endl;

hasOrder = true;
}
}

if (!hasOrder)
{
cout << "No items have been ordered yet.\n";
return;
}

cout << "\nEnter item number to remove: ";
cin >> itemNumber;

if (itemNumber < 1 || itemNumber > SIZE ||
quantities[itemNumber - 1] == 0)
{
cout << "Item is not in the current order.\n";
return;
}

quantities[itemNumber - 1] = 0;

cout << "\n"
<< items[itemNumber - 1]
<< " has been removed from the order.\n";
}


// Function to generate final bill
void generateBill(string items[], double prices[],
int quantities[], const int SIZE,
string customerName, int tableNumber)
{
double subtotal = 0;
double discount = 0;
double tax;
double total;

// Calculate subtotal
for (int i = 0; i < SIZE; i++)
{
subtotal += quantities[i] * prices[i];
}

if (subtotal == 0)
{
cout << "\nNo items have been ordered.\n";
return;
}

// Discount
if (subtotal >= 3000)
{
discount = subtotal * 0.10;
}
else if (subtotal >= 2000)
{
discount = subtotal * 0.05;
}

// Tax after discount
double discountedAmount = subtotal - discount;

tax = discountedAmount * 0.05;

total = discountedAmount + tax;

// Print Bill
cout << "\n\n";
cout << "================================================\n";
cout << " RESTAURANT BILL\n";
cout << "================================================\n";

cout << "Customer Name : " << customerName << endl;
cout << "Table Number : " << tableNumber << endl;

cout << "------------------------------------------------\n";

cout << left
<< setw(20) << "Item"
<< setw(8) << "Qty"
<< setw(10) << "Price"
<< setw(12) << "Amount"
<< endl;

cout << "------------------------------------------------\n";

for (int i = 0; i < SIZE; i++)
{
if (quantities[i] > 0)
{
double amount = quantities[i] * prices[i];

cout << left
<< setw(20) << items[i]
<< setw(8) << quantities[i]
<< setw(10) << prices[i]
<< setw(12) << amount
<< endl;
}
}

cout << "------------------------------------------------\n";

cout << fixed << setprecision(2);

cout << left << setw(30)
<< "Subtotal:"
<< "Rs. " << subtotal << endl;

cout << left << setw(30)
<< "Discount:"
<< "Rs. " << discount << endl;

cout << left << setw(30)
<< "Tax (5%):"
<< "Rs. " << tax << endl;

cout << "------------------------------------------------\n";

cout << left << setw(30)
<< "TOTAL BILL:"
<< "Rs. " << total << endl;

cout << "================================================\n";

cout << "\nThank you for visiting our restaurant!\n";
cout << "Have a nice day!\n";
}