import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("İsminizi girin: ");
        String isim = scanner.nextLine();
        
        System.out.print("Soyisminizi girin: ");
        String soyisim = scanner.nextLine();
        
        System.out.println("Merhaba " + isim + " " + soyisim + "!");
        
        scanner.close();
    }
}
