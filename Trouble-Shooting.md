#  jupyterlab 

##  Symptom 

F:\import2wikidata> pip install jupyterlab

`...

Collecting pywinpty>=0.5; os_name == "nt"
  Using cached https://files.pythonhosted.org/packages/21/ae/acbedcee475d049647e45ee949e23ca492764fcd8027a073fcf07646d47c/pywinpty-0.5.5.tar.gz
    ERROR: Command errored out with exit status 1:
     command: 'c:\program files\python38\python.exe' -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'C:\\Users\\hauser\\AppData\\Local\\Temp\\pip-install-tuu1dov8\\pywinpty\\setup.py'"'"'; __file__='"'"'C:\\Users\\hauser\\AppData\\Local\\Temp\\pip-install-tuu1dov8\\pywinpty\\setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' egg_info --egg-base 'C:\Users\hauser\AppData\Local\Temp\pip-install-tuu1dov8\pywinpty\pip-egg-info'
         cwd: C:\Users\hauser\AppData\Local\Temp\pip-install-tuu1dov8\pywinpty\
    Complete output (161 lines):
    Compiling C:\Users\hauser\AppData\Local\Temp\easy_install-6am0a8t4\Cython-0.29.13\Cython\Plex\Scanners.py because it changed.


...

`      File "c:\program files\python38\lib\site-packages\setuptools\command\easy_install.py", line 1146, in run_setup
        raise DistutilsError("Setup script exited with %s" % (v.args[0],))
    distutils.errors.DistutilsError: Setup script exited with error: Microsoft Visual C++ 14.0 is required. Get it with "Microsoft Visual C++ Build Tools": https://visualstudio.microsoft.com/downloads/
    -------------------
ERROR: Command errored out with exit status 1: python setup.py egg_info Check the logs for full command output.

F:\import2wikidata>`

same happens with `pip install gastrodon`

## Solution 

t.b.d.  - installing the Visualstudio didn't help

https://www.scivision.dev/python-windows-visual-c-14-required/

From https://www.lfd.uci.edu/~gohlke/pythonlibs/#matplotlib  got matplotlib-3.1.1-cp38-cp38-win_amd64.whl

as per https://stackoverflow.com/questions/762292/matplotlib-build-problem-error-c1083-cannot-open-include-file-ft2build-h

did 

 f/myD_pythonStuff $ pip3 install matplotlib-3.1.1-cp38-cp38-win_amd64.whl


# bash: pip: command not found
## Debian
on stretch, python2.7 is still the default
## Solution
https://stackoverflow.com/questions/38249961/install-pip-for-python-3-5

 sudo apt-get install python3-setuptools
 sudo apt-get install python3-pip 


 sudo python3.5 /usr/lib/python3/dist-packages/setuptools/command/easy_install.py pip

or

 curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py

 python3.5 get-pip.py

 pip3 install jupyterlab

# bash: jupyter: command not found
## Debian: hauser@armin2:~/workspace/import2wikidata$ jupyter notebook
 bash: jupyter: command not found
## Solution
 hauser@armin2:~/workspace/import2wikidata$ /home/hauser/.local/bin/jupyter notebook

# Jupyter Notebook with Python 3.8 - NotImplementedError
## raise NotImplementedError

  File "c:\program files\python38\lib\asyncio\events.py", line 501, in add_reader
    raise NotImplementedError

## Solution
https://stackoverflow.com/questions/58422817/jupyter-notebook-with-python-3-8-notimplementederror

/c/progscyg/Python38/lib/site-packages/tornado/platform $ cp asyncio.py asyncio.py.orig

# Jupyter Kernel Error
##   File "c:\program files\python38\lib\site-packages\jupyter_core\paths.py", line 359, in win32_restrict_file_to_user
    import win32api
ImportError: DLL load failed while importing win32api: Das angegebene Modul wurde nicht gefunden.

## Solution
?
https://github.com/jupyter/notebook/issues/4909  didn't help

==> trying python 3.7


# python 3.7 
## cannot import name 'GenericMeta' from 'typing' 
ImportError: cannot import name 'GenericMeta' from 'typing' (c:\users\hauser\appdata\local\programs\python\python37\lib\typing.py)

## Solution
?
https://github.com/hsolbrig/PyShEx/issues/17

==> trying python 3.6