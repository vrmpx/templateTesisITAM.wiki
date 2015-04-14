Hola!

Este proyecto busca crear una clase fácil y sencilla para las tesis del ITAM en LaTEX. La idea general es que los usuarios bajen los archivos del repo, los copien a su directorio de tesis e inicien a escribir su tesis. Muy parecido a lo que se hace con los archivos de LNCS u otros journals científicos.

#### Uso: (futuro)
Con los archivos cls, podemos iniciar un archivo tex con el siguiente encabezado

    \documentclass{tesisITAM}
    
    \title{Una Tesis}
    \author{Juan Perez}
    \degree{Licenciatura en Algo}
    \advisor{Dr. Alguien Famoso}
    
    \begin{document}
    \maketitle

    \end{document}

Esto debería, de entrada, definir la página de título con el logo del ITAM, los datos del autor, y su carrera. 