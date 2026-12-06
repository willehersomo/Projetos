# Projetos

Projetos avulsos feitos para aprender e praticar.

## D20: dado de 20 faces

Um **icosaedro**, o dado D20 de RPG, desenhado em C em duas versões.

### `D20/D20_2D`: SDL2

Arquivo: [`D20_SDL.c`](D20/D20_2D/D20_SDL.c)

- Os 12 vértices e as 20 faces do icosaedro são **rotacionados nos eixos X, Y e Z e projetados na tela "na mão"**, com matrizes de rotação e projeção feitas no próprio código. O desenho usa o renderizador 2D do SDL.
- Ao apertar **Espaço**, o dado sorteia um número de **1 a 20**. O resultado aparece na janela (com SDL_ttf) e também no terminal.

```bash
# Debian/Ubuntu: sudo apt install libsdl2-dev libsdl2-ttf-dev fonts-dejavu
gcc D20/D20_2D/D20_SDL.c -o d20_2d -lSDL2 -lSDL2_ttf -lm
./d20_2d
```

> A fonte usada é `/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`, que vem no pacote `fonts-dejavu`.

### `D20/D20_3D`: OpenGL + GLUT

Arquivo: [`D20_Glut.c`](D20/D20_3D/D20_Glut.c)

- O icosaedro é desenhado em 3D com OpenGL, com teste de profundidade.
- Cada face recebe uma **textura** com o seu número (`1.jpg` a `20.jpg`). As texturas são carregadas com a biblioteca [stb_image](https://github.com/nothings/stb), de Sean Barrett, e as imagens foram criadas no [Cool Text](https://cooltext.com/).
- Para **girar o dado**, clique e arraste com o mouse.

```bash
# Debian/Ubuntu: sudo apt install freeglut3-dev
cd D20/D20_3D
gcc D20_Glut.c -o d20_3d -lGL -lGLU -lglut -lm
./d20_3d
```

> Execute de dentro da pasta `D20_3D`, para que o programa encontre as imagens das faces.
