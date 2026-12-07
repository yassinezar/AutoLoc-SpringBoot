# AutoLoc - Projet Spring Boot

## Technologies
- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven

## Architecture
Le projet est organisé en couches :
- Entities : représentation des données.
- Repositories : accès à la base de données.
- Services : logique métier.
- Controllers : exposition des API REST.
- DTO et Mappers : transfert et conversion des données.

## Tests
Pour lancer les tests automatisés :

```powershell
.\mvnw.cmd clean test
```

## Lancement
Pour démarrer l'application :

```powershell
.\mvnw.cmd spring-boot:run
```
