# INFORME PRACTICA 3

Afegir la carpeta amb el codi corresponent a la pràctica i afegiu un botó a l'index inicial per accedir-hi al codi, no ha esdevingut una gran dificultat, al contrari. Com ja ha ho havia fet exactament anteriorment no m'ha costat gens.

## NOMBRE DE CARTES (OPCIONS)
Personalment el punt 4 ha sigut el més dificil. Per mi la dificultat d'aquest punt no es trobava en la dificultat del codi, mes aviat estava en entendre quins elements ens permetien recuperar l'informació de la pàgina d'opcions i com fer-los servir. 

Després de passar-hi bestanta estona, he vist que les opcions les guardem utilitzant el localStorage, i relacionan-t'ho amb la teoria, he pogut aconseguir l'element en format string (fent localStorage.getItem) i utilizant el JSON.parse ho he pogut transformar en un objecte amb els atributs de les opcions.

## DIFICULTAT I TEMPORITZADORS
Per poder mostrar les cartes inicialment he afegit un metode al objecte Vue (mostrarInicial) que s'executa dins del created. Aixi, només començar ja es mostraràn totes les cartes. Seguidament he afegit una nova variable que depenent de la dificultat, guarda un numero o un altre (aquest numero representa el nombre de segons que mostrarem les cartes). Com que anteriorment ja he creat l'objecte que representa les opcions, obtenir la dificultat no ha sigut difícil. Quan s'acaba el temps, el programa executa un segon mètode que he creat que trona a posar les cartes a back.

Inicialment, tot i escriure el mètode correctament, les cartes no s'hem mostraven. Això passava per culpa del WATCH. Per solucionar-ho he creat un nou atribut del Vue (inicial) que només deixarà executar el codi de watch quan ja s'hagin mostrat les cartes inicialment.

També he afegit el css de la pràctica anterior en aquesta 
