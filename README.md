[README.md](https://github.com/user-attachments/files/35964126/README.md)[Uploading README.md…
Smart Helmet 5.0 - Predictive Mesh Mine Safety Web App
This is a browser-based version of the prototype. No Python, Streamlit, FastAPI, or library installations are required.

How to Open
Unzip the ZIP folder.
Double-click the index.html file.
Click Start.
If your browser blocks local files, open the project folder in a terminal and run:

python -m http.server 8000
Then open:

http://localhost:8000
How to Use
Start - launches the simulation.
Pause - pauses time.
Reset - clears the state and returns to the built-in simulation.
Built-in Simulation - enables the standard predictive scenario with a gradual increase in risk.
Node 3 Failure / Node 4 Failure - simulates the loss of a mesh node. The network reconfigures routes via backup links.
Emergency in E - triggers an emergency scenario in Face E.
Load CSV - allows you to load an external file containing sensor readings.
Colors
Green - safe.
Yellow - potentially dangerous.
Red - dangerous or loss of communication.
Blue dotted lines - backup mesh route.
Small dots - miners wearing Smart Helmet 5.0. ]()
