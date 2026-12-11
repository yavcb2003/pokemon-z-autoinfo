# Pokédex de Pokémon Z

Pokédex web para **Pokémon Z**, con los 1018 Pokémon, movimientos, lugares y habilidades del juego. Tiene una pestaña **Combate** que reconoce al Pokémon rival leyendo la pantalla del juego, y te enseña su ficha sola.

**[Abrir la Pokédex](https://yavcb2003.github.io/pokemon-z-autoinfo/)**

![Captura de la Pokédex](docs/captura.png)

## Qué tiene

- **Pokémon**: búsqueda por nombre o número, filtros por tipo, por movimiento que aprende y por lugar, y opción de ver solo los salvajes o incluir megas y formas.
- **Ficha**: estadísticas base con el rango posible a un nivel dado, habilidades (también la oculta), debilidades y resistencias, evolución, dónde conseguirlo, movimientos (por nivel, MT y huevo) y datos de crianza.
- **Movimientos**, **Lugares** y **Habilidades**, cada uno con su buscador.
- **Combate**: compartes la ventana del juego, marcas una vez la zona donde sale el nombre del rival y la página lo lee con OCR ([Tesseract.js](https://tesseract.projectnaptha.com/)). Cuando cambia el rival, la ficha cambia sola.
- Tema claro y oscuro.

## Uso

Abre `index.html` (o directamente `pokedex-pokemon-z.html`) en el navegador. Todo va en un único archivo y no hace falta instalar nada. La pestaña Combate necesita internet la primera vez, para descargar Tesseract.js, y un navegador que permita compartir pantalla (Chrome, Edge o Firefox).

Todo el reconocimiento se hace en tu navegador: la imagen de la pantalla no se envía a ningún sitio.

## Licencia

El código está bajo licencia [MIT](LICENSE). Pokémon, sus nombres y sprites son © Nintendo / Game Freak / The Pokémon Company. Este es un proyecto de fans sin ánimo de lucro.
