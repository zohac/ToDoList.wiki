type(scope) : description

Type :
* build : Changements qui affectent le système de compilation ou les dépendances externes (par exemple : composer, npm, etc...)
* ci : Modifications apportées aux fichiers de configuration (exemples de portée : Travis, Codacy, etc...)
* docs : Modifications de la documentation uniquement
* feat : Une nouvelle fonctionnalité
* fix : Correction d'un bug
* perf : Un changement de code qui améliore les performances
* refactor : Un changement de code qui ne corrige pas un bogue et n'ajoute pas de fonctionnalité
* style : Changements qui n'affectent pas la signification du code (espace blanc, formatage, points-virgules manquants, etc.)
* test : Ajout de tests manquants ou correction de tests existants

Scope :
La portée doit être le nom du paquet npm affecté (tel que perçu par la personne lisant le journal des modifications généré à partir des messages de commit.
Voici la liste des scopes pris en charge :
* core
* form
* controller
* configuration
* update
* entity
* service
* security
* fixture
* repository