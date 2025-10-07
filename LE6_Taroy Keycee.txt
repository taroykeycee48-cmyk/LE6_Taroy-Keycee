#include <stdio.h>

int addition(int firstNumber, int secondNumber);
int subtraction(int firstNumber, int secondNumber);
int multiplication(int firstNumber, int secondNumber);
int division(int firstNumber, int secondNumber);

int main () {

    int choice;
    int result;
    int firstNumber;
    int secondNumber;

    printf("Enter first number: ");
    scanf("%d", &firstNumber);

    printf("Enter second number: ");
    scanf("%d", &secondNumber);

    printf("\nChoose operation:\n");
    printf("[1] Addition\n");
    printf("[2] Subtraction\n");
    printf("[3] Multiplication\n");
    printf("[4] Division\n");
    printf("[5] Exit Program\n");

    printf("\nEnter choice [1-5]: ");
    scanf("%d", &choice);

    switch (choice) {
        case 1:
        result = addition(firstNumber, secondNumber);
        printf("\n%d + %d = %d", firstNumber, secondNumber, result);
        break;

        case 2:
        result = subtraction(firstNumber, secondNumber);
        printf("\n%d - %d = %d", firstNumber, secondNumber, result);
        break;

        case 3:
        result = multiplication(firstNumber, secondNumber);
        printf("\n%d * %d = %d", firstNumber, secondNumber, result);
        break;

        case 4:
        result = division(firstNumber, secondNumber);
        printf("\n%d / %d = %d", firstNumber, secondNumber, result);
        break;

        case 5:
        printf("\nExiting program . . .");
        break;

        default:
        printf("\nInvalid choice");
    }

    return 0;

}

int addition(int firstNumber, int secondNumber) {
    return firstNumber+secondNumber;
} 
int subtraction(int firstNumber, int secondNumber) {
    return firstNumber-secondNumber;
}
int multiplication(int firstNumber, int secondNumber) {
    return firstNumber * secondNumber;
}
int division(int firstNumber, int secondNumber) {
    return firstNumber / secondNumber;
}