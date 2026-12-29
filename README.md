# Historia musical

Árbol interactivo de los géneros musicales: unos 150 géneros con su región, su año, un disco de referencia y las conexiones entre ellos.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/historia_musical/)

## Instalación

Es un único HTML, sin dependencias.

```bash
git clone https://github.com/volteret4/historia_musical.git && cd historia_musical
```

```bash
python3 -m http.server 8000
```

Abre <http://localhost:8000/ejemplo.html>.

## Uso

**Versión pública:** <https://volteret4.github.io/historia_musical/ejemplo.html>.

- Arrastra para moverte y usa la rueda (o dos dedos) para acercar.
- Pulsa un género para resaltarlo con sus conexiones; el resto se atenúa.
- El buscador filtra por género, artista, título o región.

`build.py` genera otra versión, `genretree.html`, a partir de los diagramas Mermaid de `mermaid_diagrams/`:

```bash
python3 build.py --no-db
```
