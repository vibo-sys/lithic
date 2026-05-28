# lithic

# Job Application Code Challenge - Solution

## How I found the hidden challenge
The job description contained a long, continuous block of seemingly random characters (`IyEvdXNy...`) tucked into the application instructions, indicating an encoded hidden message.

## How I decoded the original string
I recognized the string structure as standard **Base64 encoding**. I decoded the text block, which revealed that the hidden content was a Python script containing instructions for this exact application challenge.

## What this script does
The script acts as an application validation puzzle. It requires a specific runtime setup—specifically checking for a required environment flag (`DONT_PANIC=1`) to simulate safe execution—and parses the applicant's name via command-line arguments to generate a unique, successful execution confirmation and secret verification key.

## The command I ran
```bash
DONT_PANIC=1 python3 puzzle.py --candidate "Vishwas Bodani"
