# pcgsearch
PCG-based 24-bit image block compression. Achieves ~92% compression against RAW data with severe quality loss XD

Here's an idea: use it as input to Nano Banana 3 for denoising and keep the savings!

# What is this exactly?
Tries to find a 32-bit PCG seed that re-generates the 4x4 24-bit RGB block with the lowest RMSE.

# Test it out!
Play with it here: https://jsfiddle.net/4L6hag2o/

<img width="843" height="565" alt="image" src="https://github.com/user-attachments/assets/87ec181c-af53-4fab-9033-a9c089d04a12" />
