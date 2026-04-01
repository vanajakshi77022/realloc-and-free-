# realloc-and-free-
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *arr;
    int n, i, new_size;

    // Initial allocation using malloc
    printf("Enter initial number of elements: ");
    scanf("%d", &n);

    arr = (int *)malloc(n * sizeof(int));

    if (arr == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }

    printf("Enter %d elements:\n", n);
    for(i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Elements before realloc:\n");
    for(i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }

    // Reallocating memory
    printf("\nEnter new size of array: ");
    scanf("%d", &new_size);

    arr = (int *)realloc(arr, new_size * sizeof(int));

    if (arr == NULL) {
        printf("Reallocation failed\n");
        return 1;
    }

    // If new size is larger, take additional inputs
    if(new_size > n) {
        printf("Enter %d more elements:\n", new_size - n);
        for(i = n; i < new_size; i++) {
            scanf("%d", &arr[i]);
        }
    }

    printf("Elements after realloc:\n");
    for(i = 0; i < new_size; i++) {
        printf("%d ", arr[i]);
    }

    // Free allocated memory
    free(arr);

    printf("\nMemory successfully freed.\n");

    return 0;
}}
