Burp Proxy PAC Extension
========================

Description
-----------
This repository contains source and binary files for the Burp `Proxy PAC` extension.  
Ressources are organized that way:
```
+---proxy_pac.py			: Jython code of the extension
|
+---proxy-vole_20131209.jar	: JAR file of the used Proxy-vole library
```


Configuration and usage
------------------------------
0. Select the **path to the Jython interpreter** inside the `Extender` tab, in the `Python Environment` section

1. Select a folder path in the field `Folder for loading modules (optional)` of the `Extender` tab  

2. Add the **JAR file of the `Proxy-vole` library in the previous chosen folder**, it will automatically be taken into account by the extension    

3. Load the extension file `proxy_pac.py` inside the `Extender` tab: **a brand new `Proxy PAC` tab shows up next to `Alerts`**  

4. Inside the `Proxy PAC` tab, type the **URL of the proxy.PAC file**, by changing if necessary the interface (by default, localhost) and the listening port (by default, 9090) then click on `Start Proxy PAC`  
 A **successful initialization** is showed inside the Burp `Alerts`tab  
 
5. Inside the Burp `Proxy` tab, add an `Upstream Proxy Server` with the following parameters, to adapt according to those been chosen in the previous step:
    ```
    Destination host: *
    Proxy host: 127.0.0.1
    Proxy port: 9090
    ```

6. Configure the Web browser to redirect the traffic to the actual **proxy Burp** (the one configured in the Burp `Proxy` tab, **not the one configured in the Proxy PAC extension tab**)

7. Les **traces de prise en compte** du fichier `proxy.pac` apparaissent dans l'onglet de l'extension `Proxy PAC`


Dépendances
-----------
* La bibliothèque `Jython`, téléchargeable [ici](http://search.maven.org/remotecontent?filepath=org/python/jython-standalone/2.7.0/jython-standalone-2.7.0.jar)
* La bibliothèque `Proxy-vole`, incluse dans ce dépôt et téléchargeable [ici](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/proxy-vole/proxy-vole_20131209_bin.zip), qui assure l'interprétation du fichier .PAC


Copyright et licence
---------------------
Toutes les ressources de ce dépôt sont distribuées sous licence GPLv3.


Crédits
-------
* Vincent Dépériers
* Thomas Debize
