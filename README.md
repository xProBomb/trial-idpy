# trial participant check for ID reader Python

Confirms a clinical-trial participant at each visit. Built for ID reader Python in Python.

A selfie at check-in is matched to the enrolment photo so visits stay tied to one person.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

If the scores look strange, the SDK docs are the place to start.
