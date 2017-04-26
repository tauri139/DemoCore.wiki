Laadime alla .net core tools for visual studio 2015: 
https://otset.ee/1kHrf ja installime selle. 

Seejärel avame CMD for VS2015 ja kirjutame sinna: 
```
sqllocaldb info
```
Sellega kontrollime, kas on olemas mssqllocaldb. Kui on olemas, siis
```
sqllocaldb info mssqllocaldb
```
Kui sellega tekkib error `The automatic instance "mssqllocaldb" is not created`, siis tuleb käivtada mssqllocal käsklsega:

```
sqllocaldb.exe s MSSQLLocalDB
```

Avame Visual studio 2015.

Ning seejärel SQL Server Object Exploreri: `view -> SQL Server Object Explorer`. Vaatame, et andmebaas oleks olemas. 

Loome uue projekti `File->New->Project` sealt valime `Templates->Visual C#->.NET Core` ning `Console Application`. Paneme nimeks DemoConsole. 

project.jsoni alt näeme sõltuvusi, mis on installitud.

Võtame `Tools->NuGet Package Manager->Package Manager Console` ja kirjutame sinna:
```
Install-Package Microsoft.EntityFrameworkCore.SqlServer
```
seejärel: 
```
Install-Package Microsoft.EntityFrameworkCore.Tools -Pre
```

Lisame uue kausta nimega `Entities`, selleks parem klikk projektil ning `add->new folder`. 
Seejärel lisame sinna kausta uue klassi nimega `Actor`, selleks parem klikk kaustal ja `add->new class`.

Klassi lisame mõned lihtsad omadused - Id, nimi, vanus ja kas nad on võitnud academy awardy või mitte. Kiiremaks lisamiseks kirjutame prop ning vajutame 2 korda tab.
```
namespace DemoConsole.Entities
{
    public class Actor
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public int Age { get; set; }
        public bool AcademyWinner { get; set; }
    }
}
```

Lisame `Entities` kausta veel ühe klassi nimega `ActorDbContext`. Selleks parem klikk kaustal ja `add->new class`.

Pärime omadused DbContext'ilt (`public class ActorDbContext : DbContext`), et VS aru saaks sellest siis impordime nimeruumi - Ctrl + . ning valime sealt `using Microsoft.EntityFrameworkCore`.

Kasutades prop ning tab + tab lisame omaduse. Ning lisame rea, mis teeb mingit magicut ja annab edasi andmed, mida Entity Framework meile annab.
``` 
    public class ActorDbContext : DbContext
    {
        public DbSet<Actor> Actors { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionBuilder)
        {
            optionBuilder.UseSqlServer(@"Server=(localdb)\mssqllocaldb;Database=ActorDb;Trusted_Connection=True");
        }    
    }
```

Võtame `Tools->NuGet Package Manager->Package Manager Console` ning kirjutame sinna:
```
Add-Migration InitialMigration
```
Sellega hoitakse andmebaase sünkroonis loodud mudelitega.
Selleks, mikratsioon toimuks, kirjutame ´Package Manger Console´'i käskluse:
```
Update-Database
```
Kuna see on esimene kord, siis luuakse ka tabel enne kui migratsioon toimub. 

`SQL Server Object Explorer`'ist saab vaadata, kas andmebaas ka loodi (refresh kõigepealt). Peaks asuma `SQL Server -> (localdb)\MSSQLLocalDB(SQL Server 13.0...) ->Databases->ActorDb`.

Loome esimese näitleja andmebaasi käsitsi, selleks parem klikk dbo.Actors tabelil ja sealt `view data`. Id luuakse automaatselt peale teiste andmete sisestamist. Lisame tabelisse: False - 54 - James Baldwin.

Pole väga mõtet neid käsitsi lisada, seega liigume edasi. 

Program.cs faili kirjutame using tab + tab ning kirjutame sulgudesse `var db = new ActorDbContext()`, Ctrl + . ning impordime nimeruumi `using DemoConsole.Entities`. Lõpuks näeb kood välja selline:
```
        public static void Main(string[] args)
        {
            using (var db = new ActorDbContext)
            {
                db.Actors.AddRange(new Actor { Name = "Bruce Lee", Age = 75, AcademyWinner = false },
                    new Actor { Name = "Madonna", Age = 58, AcademyWinner = true });

                var count = db.SaveChanges();
                Console.WriteLine($"{count} records added");

                foreach (var Actor in db.Actors)
                {
                    Console.WriteLine($"Name - {Actor.Name},\t\t" + $"Age: {Actor.Age},\t\t" + $"Academy Winner: 
                       {Actor.AcademyWinner}");
                }
                Console.ReadLine();
            }
        }
```

Käivitame rakenduse kasutades Ctrl + F5. Iga kord kui rakendus käivitada, siis lisab see andmebaasi andmed.