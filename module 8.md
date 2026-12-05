## EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
## Aim:
To write a C program print the lowercase English word corresponding to the number
## Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the program.
 
## Program:

```
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    if (n >= 71 && n <= 79) {
        switch (n) {
            case 71: printf("seventy one\n"); break;
            case 72: printf("seventy two\n"); break;
            case 73: printf("seventy three\n"); break;
            case 74: printf("seventy four\n"); break;
            case 75: printf("seventy five\n"); break;
            case 76: printf("seventy six\n"); break;
            case 77: printf("seventy seven\n"); break;
            case 78: printf("seventy eight\n"); break;
            case 79: printf("seventy nine\n"); break;
        }
    } 
    else if (n > 79) {
        printf("Greater than 79\n");
    }

    return 0;
}

```



## Output:

<img width="631" height="288" alt="Screenshot 2026-11-29 082650" src="https://github.com/user-attachments/assets/ac7f5364-5da3-4c6f-999e-7f7d66db1973" />





## Result:
Thus, the program is verified successfully
 
## EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .
Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.
## Algorithm:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
## Program:
```

#include <stdio.h>

int main()
{
    char a[50];
    int i, j, c;

    printf("Enter a string: ");
    scanf("%49s", a);

    for(i = 0; i <= 9; i++)
    {
        c = 0;

        for(j = 0; a[j] != '\0'; j++)
        {
            if(a[j] == i + '0')
            {
                c++;
            }
        }

        printf("%d ", c);
    }

    return 0;
}
```


## Output:


<img width="286" height="75" alt="Screenshot 2026-11-29 091424" src="https://github.com/user-attachments/assets/1602a70d-93a8-4ee1-865a-a9218bddaddc" />




## Result:
Thus, the program is verified successfully

## EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.
## Aim:
To write a C program to print all of its permutations in strict lexicographical order.

## Algorithm:
1.	Start
2.	Declare variables s (pointer to an array of strings) and n (number of strings)

3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings
4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s
5.	Permutation Generation Loop
6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s
7.	End
 
## Program:
```
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#define MAX 10
#define LEN 100

void swap(char arr[MAX][LEN],int i,int j)
{
    char temp[LEN];
    strcpy(temp,arr[i]);
    strcpy(arr[i],arr[j]);
    strcpy(arr[j],temp);
}
int next_permutation(char arr[MAX][LEN],int n){
    int i=n-2;
    while(i>=0 && strcmp(arr[i],arr[i+1])>=0)i--;
    if(i<0) return 0;
    int j=n-1;
    while(strcmp(arr[i],arr[j])>=0)j--;
    swap(arr,i,j);
    int left =i+1,right=n-1;
    while(left<right) swap(arr,left++,right--);
    return 1;
}
int cmp(const void*a,const void*b){
    return strcmp((char*)a,(char*)b);
}
int main()
{
    int n;
    scanf("%d",&n);
    char arr[MAX][LEN];
    for(int i=0;i<n;i++) scanf("%s",arr[i]);
    qsort(arr,n,LEN,cmp);
    do{
        for(int i=0;i<n;i++) printf("%s ",arr[i]);
        printf("\n");
    }while(next_permutation(arr,n));
}
```

## Output:


<img width="325" height="287" alt="Screenshot 2026-11-29 084122" src="https://github.com/user-attachments/assets/e1d2c81b-d8a5-40e3-9476-bc19226fe8ae" />


## Result:
Thus, the program is verified successfully
 
## EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS SHOWN BELOW.
## Aim:
To write a C program to print a pattern of numbers from 1 to n as shown below.
## Algorithm:
1.	Start
2.	Declare integer variables n, i, j, min
3.	Read the value of n from the user
4.	Calculate the length of the side of the square matrix: len = n * 2 - 1
5.	Matrix Generation Loop
6.	Calculate min as the minimum distance to the borders
7.	End
 
## Program:

```
#include<stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    int size=2*n-1;
    for(int i=0;i<size;i++)
    {
        for(int j=0;j<size;j++)
        {
            int value=n-(i<j?(i<size-j-1?i:size-j-1):(j<size-i-1?j:size-i-1));
            printf("%d ",value);
        }
        printf("\n");
    }
}
```

## Output:


<img width="487" height="500" alt="Screenshot 2026-11-29 084224" src="https://github.com/user-attachments/assets/7702b31a-0672-4e51-951b-3ff0c02adafb" />



## Result:
Thus, the program is verified successfully

## EXP NO:10 C PROGRAM TO FIND A SQUARE  OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

## Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

## Algorithm:

1.	Start.
2.	Define a function square() with no parameters. This function will return an integer value.
3.	Inside the function:
o	Declare an integer variable to store the number.
o	Ask the user to input a number.
o	Calculate the square of the number (multiply the number by itself).
o	Return the squared value.
4.	In the main function:
o	Call the square() function and display the result.
5.	End.

## Program:

```
#include <stdio.h>
void square();
int main(){
    
    square();
    return 0;
}
void square(){
    int a;
    scanf("%d",&a);
    float ans = a*a;
    printf("The square of %d is : %.2f",a,ans);
}
```




## Output:


<img width="800" height="200" alt="Screenshot 2026-11-29 084309" src="https://github.com/user-attachments/assets/c061e9be-908d-4605-8078-28be513bfb46" />





## Result:
Thus, the program is verified successfully



























EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
Aim:
To write a C program print the lowercase English word corresponding to the number
Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the program.
 
Program:

```
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    if (n >= 71 && n <= 79) {
        switch (n) {
            case 71: printf("seventy one\n"); break;
            case 72: printf("seventy two\n"); break;
            case 73: printf("seventy three\n"); break;
            case 74: printf("seventy four\n"); break;
            case 75: printf("seventy five\n"); break;
            case 76: printf("seventy six\n"); break;
            case 77: printf("seventy seven\n"); break;
            case 78: printf("seventy eight\n"); break;
            case 79: printf("seventy nine\n"); break;
        }
    } 
    else if (n > 79) {
        printf("Greater than 79\n");
    }

    return 0;
}

```



Output:

<img width="631" height="288" alt="Screenshot 2026-11-29 082650" src="https://github.com/user-attachments/assets/ac7f5364-5da3-4c6f-999e-7f7d66db1973" />





Result:
Thus, the program is verified successfully
 
EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .
Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.
Algorithm:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
Program:
```

#include <stdio.h>

int main()
{
    char a[50];
    int i, j, c;

    printf("Enter a string: ");
    scanf("%49s", a);

    for(i = 0; i <= 9; i++)
    {
        c = 0;

        for(j = 0; a[j] != '\0'; j++)
        {
            if(a[j] == i + '0')
            {
                c++;
            }
        }

        printf("%d ", c);
    }

    return 0;
}
```


Output:


<img width="286" height="75" alt="Screenshot 2026-11-29 091424" src="https://github.com/user-attachments/assets/1602a70d-93a8-4ee1-865a-a9218bddaddc" />




Result:
Thus, the program is verified successfully

EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.
Aim:
To write a C program to print all of its permutations in strict lexicographical order.

Algorithm:
1.	Start
2.	Declare variables s (pointer to an array of strings) and n (number of strings)

3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings
4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s
5.	Permutation Generation Loop
6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s
7.	End
 
Program:
```
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#define MAX 10
#define LEN 100

void swap(char arr[MAX][LEN],int i,int j)
{
    char temp[LEN];
    strcpy(temp,arr[i]);
    strcpy(arr[i],arr[j]);
    strcpy(arr[j],temp);
}
int next_permutation(char arr[MAX][LEN],int n){
    int i=n-2;
    while(i>=0 && strcmp(arr[i],arr[i+1])>=0)i--;
    if(i<0) return 0;
    int j=n-1;
    while(strcmp(arr[i],arr[j])>=0)j--;
    swap(arr,i,j);
    int left =i+1,right=n-1;
    while(left<right) swap(arr,left++,right--);
    return 1;
}
int cmp(const void*a,const void*b){
    return strcmp((char*)a,(char*)b);
}
int main()
{
    int n;
    scanf("%d",&n);
    char arr[MAX][LEN];
    for(int i=0;i<n;i++) scanf("%s",arr[i]);
    qsort(arr,n,LEN,cmp);
    do{
        for(int i=0;i<n;i++) printf("%s ",arr[i]);
        printf("\n");
    }while(next_permutation(arr,n));
}
```

Output:


<img width="325" height="287" alt="Screenshot 2026-11-29 084122" src="https://github.com/user-attachments/assets/e1d2c81b-d8a5-40e3-9476-bc19226fe8ae" />


Result:
Thus, the program is verified successfully
 
EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS
SHOWN BELOW.
Aim:
To write a C program to print a pattern of numbers from 1 to n as shown below.
Algorithm:
1.	Start
2.	Declare integer variables n, i, j, min
3.	Read the value of n from the user
4.	Calculate the length of the side of the square matrix: len = n * 2 - 1
5.	Matrix Generation Loop
6.	Calculate min as the minimum distance to the borders
7.	End
 
Program:

```
#include<stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    int size=2*n-1;
    for(int i=0;i<size;i++)
    {
        for(int j=0;j<size;j++)
        {
            int value=n-(i<j?(i<size-j-1?i:size-j-1):(j<size-i-1?j:size-i-1));
            printf("%d ",value);
        }
        printf("\n");
    }
}
```

Output:


<img width="487" height="500" alt="Screenshot 2026-11-29 084224" src="https://github.com/user-attachments/assets/7702b31a-0672-4e51-951b-3ff0c02adafb" />



Result:
Thus, the program is verified successfully

EXP NO:10 C PROGRAM TO FIND A SQUARE  OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

Algorithm:

1.	Start.
2.	Define a function square() with no parameters. This function will return an integer value.
3.	Inside the function:
o	Declare an integer variable to store the number.
o	Ask the user to input a number.
o	Calculate the square of the number (multiply the number by itself).
o	Return the squared value.
4.	In the main function:
o	Call the square() function and display the result.
5.	End.

Program:

```
#include <stdio.h>
void square();
int main(){
    
    square();
    return 0;
}
void square(){
    int a;
    scanf("%d",&a);
    float ans = a*a;
    printf("The square of %d is : %.2f",a,ans);
}
```




Output:


<img width="800" height="200" alt="Screenshot 2026-11-29 084309" src="https://github.com/user-attachments/assets/c061e9be-908d-4605-8078-28be513bfb46" />





Result:
Thus, the program is verified successfully



























