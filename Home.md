test

public static void main(String[] args) throws Exception {
        int [] lista = {5,7,8,3,12,45,88};
         visualizar(lista);
        if(lista.length % 2 == 0){
            int aux;
            for (int i=0; i<lista.length/2; i++) {
                 System.out.println(i);
                aux = lista[i];
                 System.out.println(lista[lista.length-1-i]);
                lista[i] = lista[lista.length-1-i];
                lista[lista.length-1-i] = aux;
            }
            visualizar(lista);
        }
    }
    
    private static void visualizar(int[] array){
        String cadena = "Array: ";
        for (int i = 0; i < array.length; i++) {
            cadena += array[i] + ", ";
        }
        cadena = cadena.substring(0, cadena.length()-2);
        System.out.println(cadena);
    }
