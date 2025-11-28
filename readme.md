# Quiz file format

Dit document is een omschrijvning van de regels voor een quiz bestand. Het doel is om een formaat te definiëren dat makkelijk te lezen in tekst en eenvoudig te parsen is door een computerprogramma.
deze is gemaakt voor IT-learn maar is ook bruikbaar voor andere websites of applicaties die quizzen willen implementeren.

## doelen

- Eenvoudig te lezen en te schrijven door mensen
- Eenvoudig te parsen door computers
- Ondersteuning voor verschillende vraagtypes
- Ondersteuning voor afbeeldingen en media
- Markdown ondersteuning voor rijke tekst
- Makkelijk te parsen in python, javascript en typescript

## Bestandsstructuur

We gebruiken xml als bestandsstructuur. Een quiz bestand begint met een `<quiz>` tag en eindigt met een `</quiz>` tag. Binnen de quiz tag kunnen meerdere `<question>` tags staan, elk vertegenwoordigt een vraag.
