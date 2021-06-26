it's available from pip.

`pip install qic --upgrade`

you can run it as,

`python -mqic`

or just,

`qic`

note, if you install it as non-root user, it's placed in ~/.local/bin folder, so either refer the full path or add to your **PATH**.

note 2, by default, qic read output from pipe line or a file specified by -f, so, use `qic -h` for help info. If you just type qic followed by enter, you will find it "hang" there:) 

```bash
[yonghang@mtp ~]$ sudo python3 -mpip install qic --upgrade
WARNING: Running pip install with root privileges is generally not a good idea. Try `python3 -m pip install --user` instead.
Collecting qic
  Using cached qic-1.0.9.tar.gz (14 kB)
Requirement already satisfied: wcwidth in /usr/local/lib/python3.9/site-packages (from qic) (0.2.5)
Requirement already satisfied: pyyaml in /usr/local/lib64/python3.9/site-packages (from qic) (5.4.1)
Requirement already satisfied: xmltodict in /usr/local/lib/python3.9/site-packages (from qic) (0.12.0)
Requirement already satisfied: dicttoxml in /usr/local/lib/python3.9/site-packages (from qic) (1.7.4)
Requirement already satisfied: pygments in /usr/local/lib/python3.9/site-packages (from qic) (2.9.0)
Requirement already satisfied: prompt_toolkit in /usr/local/lib/python3.9/site-packages (from qic) (3.0.19)
Using legacy 'setup.py install' for qic, since package 'wheel' is not installed.
Installing collected packages: qic
    Running setup.py install for qic ... done
Successfully installed qic-1.0.9
[~]$ 
[~]$ 
[~]$ which qic
/usr/local/bin/qic
[~]$ 
[~]$ qic -h
usage: qic [-h] [-f INFILE] [-t SRCTYPE] [-i INDENT] [-l ROWS] [-m MODULES] [-K KEYS_INCLUDED] [-E KEYS_EXCLUDED] [-F] [-s] [-I] [-p] [-c]
           [-C] [-X]
           [code]

positional arguments:
  code                  code to compile. may be a file.

optional arguments:
  -h, --help            show this help message and exit
  -f INFILE, --infile INFILE
                        input file
  -t SRCTYPE, --srctype SRCTYPE
                        JSON,YAML or XML
  -i INDENT, --indent INDENT
                        how many spaces for indent. default 4.
  -l ROWS, --rows ROWS  use this to shrink each list included. useful for DS including too many records.
  -m MODULES, --modules MODULES
                        import modules.
  -K KEYS_INCLUDED, --keys KEYS_INCLUDED
                        only keep these keys.
  -E KEYS_EXCLUDED, --nokeys KEYS_EXCLUDED
                        these keys should be excluded.
  -F, --functionize     wrap code into an internal function
  -s, --rawstr          output raw stings for easy grep
  -I, --interactive     interactive mode
  -p, --plain           force no color code
  -c, --compact         dump data structure in compact mode
  -C, --keepcolor       do not remove ANSI color code from input stream.
  -X, --debug           debug mode

```

```json
[~]$ cat ~/Projects/qic/test/s1.json | qic  "_[].{quantity,unit_cost}"  
[
  {
    "quantity": 261,
    "unit_cost": "$10.47"
  },
  {
    "quantity": 292,
    "unit_cost": "$8.74"
  },
  {
    "quantity": 211,
    "unit_cost": "$20.53"
  }
]
```


