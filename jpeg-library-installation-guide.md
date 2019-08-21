# Guide d'installation en français

Pour pouvoir utiliser le package jpeg de la librairie python pysteg

- on suppose que le répertoire de travail est rep
	
```cd rep```

- y coller le contenu du répertoire jpeg de la librairie pysteg. Ce répertoire jpeg contient le code source nécessaire pour la compilation du package jpeg

- modifier le script setup.py se trouvant dans le répertoire jpeg. Il doit contenir seulement les lignes suivantes :

```
#! /usr/bin/env python
# $Id: setup.py 1494 2009-04-30 13:10:41Z css1hs $

from distutils.core import setup, Extension
import numpy.distutils.misc_util

setup(
  ext_modules = [
    Extension ( "jpegObject",
      sources=["jpegobject.c"],
      library_dirs=[ "jpeglib" ],
      include_dirs=numpy.distutils.misc_util.get_numpy_include_dirs(),
      libraries=[ "jpeg" ],
    ),
  ],
)
```

Note that the include_dirs given here are due to a bug in Ubuntu -> Check it for your system.

- compiler la librairie jpeg C se trouvant dans le répertoire jpeglib via les commandes suivantes :
```
	cd jpeg/jpeglib
	cp Makefile.linux Makefile
	make clean && make
```

- la librairie libjpeg.a est ansi créée dans le répertoire jpeg/jpeglib

- dans le répertoire jpeg, supprimer jpegObject.so si ce dernier existe et relancer sa compilation via les commandes suivantes :
```
	cd .. (on se trouve alors dans le répertoire jpeg)
	rm jpegObject.so
	python setup.py build_ext --inplace
```
- lancer le script python faisant appel au package jpeg. Ce dernier doit se trouver dans le répertoire rep :
```
	cd .. (on se trouve alors dans le répertoire rep)
	python exemple_J_UNIWARD.py 
```


# English installation guide
### Excuse for any mistakes, I am not a native in either language

In order to use the jpeg package of the python pysteg library

- we suppose that the working directory is called rep
	
```cd rep```

- in there, copy the content of the jpeg directory of the pysteg library. This directory contains the source code that is necessary for the jpeg package's compilation

- modify the script setup.py that can be found in the jpeg directory. It has to only contain the following lines:

```
#! /usr/bin/env python
# $Id: setup.py 1494 2009-04-30 13:10:41Z css1hs $

from distutils.core import setup, Extension
import numpy.distutils.misc_util

setup(
  ext_modules = [
    Extension ( "jpegObject",
      sources=["jpegobject.c"],
      library_dirs=[ "jpeglib" ],
      include_dirs=numpy.distutils.misc_util.get_numpy_include_dirs(),
      libraries=[ "jpeg" ],
    ),
  ],
)
```

Note that the include_dirs given here are due to a bug in Ubuntu -> Check it for your system.

- compile the jpeg C library that can be found in the directory jpeglib by entering the following commands:
```
	cd jpeg/jpeglib
	cp Makefile.linux Makefile
	make clean && make
```

- thus, the library libjpeg.a is created in the directory jpeg/jpeglib

- in the jpeg directory, delete jpebObject.so if it exists and relaunch its compilation by entering the following commands:
```
	cd .. (so that we find ourselves in the jpeg directory)
	rm jpegObject.so
	python setup.py build_ext --inplace
```
- launch the python script using the jpeg package. In order to do this we need to be in the rep directory :
```
	cd .. (so that we find ourselves in the rep directory)
	python exemple_J_UNIWARD.py 
```