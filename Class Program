    internal class Program
    {
        static List<CuentaBancaria> cuentas = new List<CuentaBancaria>();         
        static Transaccion trans = new Transaccion();

        
        static void Main(string[] args)
        {
            int opcion = 0;
            while (opcion != 5)
            {                
                try
                {                                      
                    Console.WriteLine("      ");
                    Console.WriteLine("******* Bienvenido al Sistema Bancario ******");
                    Console.WriteLine("*********************************************");

                    Console.WriteLine("1. CREAR CUENTA");
                    Console.WriteLine("2. DEPOSITAR EN CUENTA");
                    Console.WriteLine("3. RETIRAR DE CUENTA");
                    Console.WriteLine("4. CONSULTAR SALDO");
                    Console.WriteLine("6. MOSTRAR CUENTAS");
                    Console.WriteLine("5. SALIR ");
                    Console.WriteLine("ESCOJA UNA OPCION");
                   

                    if (int.TryParse(Console.ReadLine(), out opcion))
                    {               
                        switch (opcion)
                        {
                            case 1:
                                var newCuenta = new CuentaBancaria(); // Se instancia la clase CuentaBancaria
                                newCuenta.crearNumeroCuenta();                               
                                newCuenta.crearNombre();
                                newCuenta.crearApellido();
                                newCuenta.verSaldo();
                                cuentas.Add(newCuenta);   // Esto guarda los datos en la lista
                                Console.WriteLine("Cuenta creada con exito");
                                Console.WriteLine("Presione cualquier tecla para volver al menu anterior");
                                Console.ReadKey();
                                Console.Clear();
                                break;

                            case 2:

                                Console.WriteLine("Numero de la cuenta:");
                                var numCuentaDeposito = Console.ReadLine(); // Lee la cuenta ya creada para buscarla en la lista
                                var cuentaDeposito = cuentas.FirstOrDefault(c => c.NumeroCuenta == numCuentaDeposito); // busca en la lista la cuenta ya creada                             
                                if (cuentaDeposito == null)
                                {
                                    Console.WriteLine("La cuenta no existe. Presione cualquier tecla para volver al menu anterior");
                                    Console.ReadKey();
                                    Console.Clear();                                    
                                }
                                else
                                {
                                    try
                                    {
                                        Console.WriteLine($"Bienvenido {cuentaDeposito.NombreCliente} su saldo actual es ${cuentaDeposito.Saldo} ");
                                        trans.depositar(cuentaDeposito); // metodo de transaccion que recibe como parametro la variable cuenta de la lista
                                        Console.WriteLine($"Sr {cuentaDeposito.NombreCliente} {cuentaDeposito.ApellidoCliente} su nuevo saldo es: ${cuentaDeposito.Saldo}");
                                        Console.WriteLine("Presione cualquier tecla para volver al menu anterior");
                                        Console.ReadKey();
                                        Console.Clear();
                                        break;
                                    }
                                    catch (Exception ex)
                                    {
                                        Console.WriteLine("Ocurrio un error, intentelo nuevamente: " + ex.Message);
                                    }
                                } 
                                break;


                            case 3:
                                Console.WriteLine("Numero de la cuenta:");
                                var numCuentaRetiro = Console.ReadLine(); // lee la cuenta ya creada
                                var cuentaRetiro = cuentas.FirstOrDefault(c => c.NumeroCuenta == numCuentaRetiro); // busca en la lista la cuenta ya creada
                                if (cuentaRetiro == null)
                                {
                                    Console.WriteLine("La cuenta no existe. Presione cualquier tecla para volver al menu anterior");
                                    Console.ReadKey();
                                    Console.Clear();                                   
                                }
                                Console.WriteLine($"Bienvenido {cuentaRetiro.NombreCliente} su saldo actual es ${cuentaRetiro.Saldo} ");

                                trans.retirar(cuentaRetiro); // se pasa la variable por parametro
                                Console.WriteLine($"Sr {cuentaRetiro.NombreCliente} su nuevo saldo es: ${cuentaRetiro.Saldo}"); 
                                Console.WriteLine("Presione cualquier tecla para volver al menu anterior");
                                Console.ReadKey()   ;
                                Console.Clear();
                                break;    
    
                            case 4:
                                Console.WriteLine("Numero de la cuenta:");
                                var numCuentaConsulta = Console.ReadLine();
                                var cuentaConsultaSaldo = cuentas.FirstOrDefault(c => c.NumeroCuenta == numCuentaConsulta);
                                Console.WriteLine($"Bienvenido {cuentaConsultaSaldo.NombreCliente} su saldo actual es ${cuentaConsultaSaldo.Saldo} ");

                                cuentaConsultaSaldo.verSaldo();
                                Console.WriteLine("Presione cualquier tecla para volver al menu anterior");
                                Console.ReadKey();
                                Console.Clear();
                                break;

                            case 5: Console.WriteLine("Hasta pronto"); break;

                            case 6:

                                if(cuentas.Count == 0)
                                {
                                    Console.WriteLine("No hay cuentas creadas aun");
                                    Console.WriteLine("Presione cualquier tecla para volver al menu anterior");
                                    Console.ReadKey();
                                    Console.Clear();
                                    break;
                                }
                                Console.WriteLine("Lista de cuentas creadas:");
                                foreach (var cuenta in cuentas)
                                {
                                    Console.WriteLine($"Cuenta: {cuenta.NumeroCuenta}, Cliente: {cuenta.NombreCliente} {cuenta.ApellidoCliente}, Saldo: ${cuenta.Saldo}");
                                }
                                Console.WriteLine("Presione cualquier tecla para volver al menu anterior");
                                Console.ReadKey();
                                Console.Clear();
                                break;


                            default: Console.WriteLine("Seleccione una opcion valida, presione cualquier tecla para continuar");
                                Console.ReadKey();
                                Console.Clear(); 
                                break;
                        }

                    }
                    else
                    {
                        Console.WriteLine("opcion invalida, intentelo nuevamente");
                        Console.WriteLine("Presione una tecla para continuar");
                        Console.ReadKey();
                        Console.Clear();
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine("ocurrio un error, vuelvalo a intentar: " + ex.Message);
                }
               
            }
        }
    }
}
