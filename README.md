# Book-database
// Online C compiler to run C program online
#include <stdio.h>
struct book {
   char book_name[20];
   int resister_no;
   int price;
    
};

int main() {
    int i,j;
    struct book B[5],temp;
     
    for(i=0; i<3; i++){
        printf("enter book name:");
        scanf("%s",&B[i].book_name);
        printf("enter resister no.:");
        scanf("%d",&B[i].resister_no);
        printf("enter price:");
        scanf("%d",&B[i].price);
    }
    
    for(i=0; i< 3-1; i++){
        for(j=i+1; j<3; j++){
            if(B[i].resister_no >B[j].resister_no){
                temp = B[i];
                B[i] = B[j];
                B[j] = temp;
            }
        }
    }
    printf("\n----------------------------------------------------------------------\n");
  for(i=0; i<3; i++){
        printf("\nbook_name: %s",B[i].book_name);
        printf("\nresister_no: %d",B[i].resister_no);
        printf("\nprice: %d",B[i].price);
        }  
   printf("\n-------------------------------------------------------------------------\n");
    return 0;
}
