import java.util.Scanner;
public class lap1ex {
public static void main(String[] args){
  Scanner input=new Scanner(System.in);
 
  int[] num;// declare array
  num=new int [3]; //set 
  int[] number= {2,4,3,2,4,4};// to decler and set numbeer i choice for array
 int [] numb =new int [4];//declare and set
 
 num=numb;//to make num like numb
 System.out.print(num.length);//to know what the length of array= 4
 
// i will write a program let user select the length and input the number the want and sum
 System.out.println("enter how many numbers do u want in arrray");
 int numarray=input.nextInt();// user enter the number of array
 System.out.println("enter do u numbers do u want in arrray");
 int[] n=new int[numarray];//declar and set the numbers in array
 int sum=0;
 for(int i=0;i<n.length;i++ ){//or i<numarray give the same vale
   n[i]=input.nextInt();
   sum+=n[i];}
 System.out.println("the sum"+sum);
 //the program works 

 //i want make number array revers
 for(int i=number.length-1;i>=0;i--){
 System.out.println("the array is revers"+number[i]+" ") ;}
 
//now i want to display array with two ways
 //1
 int[]arrayshow=new int[4];//this way we have 4 rows all 0 if we want to give numbers after :arrayshow[0]=3;....do same to all numbers
 arrayshow[2]=3;//i want give small exampel its will shows:0030
 for(int i=0;i<arrayshow.length;i++){//use for loop so we display all array element
 System.out.println(" the display arrayshowelement"+arrayshow[i]);}
 //2 way esaier
 for(int arraydis:arrayshow){//سهل واسرع
 System.out.println("this display arraydiselement"+arraydis);}

//random array
 int [] arrayrand= new int[4];
 for(int i=0;i<arrayrand.length;i++){
  arrayrand[i]=(int)(Math.random()*10);
 System.out.println("the number in random array "+i+"is"+arrayrand[i]);}
 
 //find the max and min in array 
 int[] maxminarray={2,3,2,5};
 System.out.println("now we will show the max and min in this array"+maxminarray[0]+maxminarray[1]+maxminarray[2]+maxminarray[3]);
 int max=maxminarray[0];
 int min=maxminarray[0];
 for(int i=0;i<maxminarray.length;i++){
 if(maxminarray[i]>max){
     max=maxminarray[i];//هنا نعدل على قيمه ماكس علشان طلع في اكبر منه
 if(maxminarray[i]<min)
     min=maxminarray[i];}//نفس الشي يارب ماانساه بس سهل هو يقارن بالقيمه الي حطيناها بعدين يعدل عليها اذا لقى قيمه اكبر
 }
 System.out.println("now we will show the max "+max+"and min in this array"+min);
 
 //know who many positev num in array and negative
 int []posnegarray={1,-2,3,-4,3};
 int pos=0;
 int neg=0;
 for(int i=0;i<posnegarray.length;i++){
 if (posnegarray[i]<0){
     ++neg;}
 else if(posnegarray[i]>0){
     ++pos;}
 } System.out.println("the array is posnegarray={1,-2,3,-4,3} now we will show the neg "+neg+"and pos in this array"+pos);


 // how to search an array for specific value 1
 String[] search1={"bmw","ford","corolla","porch"};
 System.out.print("enter tolh car");
 String car1="corolla";
 for(int i=0;i<search1.length;i++){
 if(car1==search1[i])
     System.out.println("the elemnt found in"+i);}
 
 //search by user input 2 ماراح يجي بس فضول 
 String[] search={"bmw","ford","corolla","porch"};
 System.out.print("enter tolh car");
 String car=input.next().toLowerCase();//عشان يتجاهل كيف شكل الحروف
 for(int i=0;i<search.length;i++){
 if(car.equals(search[i]))
     System.out.println("the elemnt found in"+i);}
    
 
 
 //how to know the 2 array is equal
 int []a={2,3,2};
 int [] b={2,3,2};
 boolean equal=true;
 if(a.length!=b.length){//first the length if it equal or not
     equal=false;
 }else {
for(int i=0;i<a.length;i++){//secend if the letters equal or not
if(a[i]!=b[i]){
   equal=false;
           break;
} } } if(equal!=true){System.out.println("the two array not equal ");}
else{ System.out.println("the two array  equal "); }
    
//find the factorial !
System.out.print("the factorial of facarray={4,5,6}" +
" ");
int[] facarray={4,5,6};
for(int i=0;i<facarray.length;i++){
int numfac=1;//if i put 0 will be wrong
for(int k=1;k<=facarray[i];k++){// "<=" مرهههه مهم
 numfac=numfac*k;}
  System.out.println("the factorial of " + facarray[i] + " = " + numfac);}

     //  type casting// convert values 
     char[] conv={'A','B','C'};
     int[] intcon=new int[conv.length];
     for(int i=0;i<conv.length;i++){
        intcon[i]=(int) conv[i];
     System.out.print("converts char to int"+conv[i]+"to int"+intcon[i]);}
    }}
