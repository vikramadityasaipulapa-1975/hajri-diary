# Hajri Diary

A voice-first wage diary for migrant daily-wage construction workers in Hyderabad.
Workers log site, hours and promised wage by speaking. On Saturday the app reads out
what they are owed and, if they were not paid, prepares a one-page wage claim.

## Run

    docker compose up --build

Open http://localhost:8080 in Chrome or Edge and allow the microphone.
No API keys or secrets are needed. Speech uses the browser's built-in Web Speech API.

## Demo script

1. Pick a language (Hindi, Telugu, English) and tap the mic.
2. Answer: site, hours, promised wage. The app repeats them back; say yes.
3. Stay silent or mumble once to see the retry, then the big tap buttons.
4. Tap Simulate Saturday, say "no", say "yes" to send to a helper, then Save as PDF.

## Known limitations

- The missed call is simulated by the mic button in the browser. Real telephony
  (for example Exotel or Twilio) and keypad-phone support are the next step.
- Data is stored in the browser (localStorage); there is no server or database yet.
- Speech recognition quality depends on the browser and language. Odia and Santhali
  are not supported yet.
- On "no" at confirmation the flow restarts from the first question.
- Claims are generated on screen and saved as PDF through the browser print dialog.
