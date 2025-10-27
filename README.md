# SAIVOICE-
I create a voice assistant for students, older to help in any language 
import speech_recognition as sr
import pyttsx3
import webbrowser
import datetime
import sys
import time

# Initialize TTS engine
engine = pyttsx3.init()
engine.setProperty('rate', 160)  # speech rate

def speak(text):
    print("Assistant:", text)
    engine.say(text)
    engine.runAndWait()

# Recognize speech from microphone
recognizer = sr.Recognizer()
mic = sr.Microphone()

def listen(timeout=5, phrase_time_limit=6):
    with mic as source:
        recognizer.adjust_for_ambient_noise(source, duration=0.7)
        print("Listening...")
        try:
            audio = recognizer.listen(source, timeout=timeout, phrase_time_limit=phrase_time_limit)
            query = recognizer.recognize_google(audio, language="en-IN")  # supports 'hi-IN' too
            print("You:", query)
            return query.lower()
        except sr.WaitTimeoutError:
            print("No speech detected (timeout).")
            return ""
        except sr.UnknownValueError:
            print("Could not understand audio.")
            return ""
        except sr.RequestError as e:
            print("Speech recognition request failed; check internet. Error:", e)
            return ""

# Command handling
def handle_query(q):
    if q == "":
        return

    if any(x in q for x in ["hello", "hi", "hey", "hii"]):
        speak("Hello! Kaise ho? Main aapki kaise madad kar sakta hoon?")
        return

    if "time" in q or "samay" in q:
        now = datetime.datetime.now().strftime("%I:%M %p")
        speak(f"Abhi ka samay hai {now}")
        return

    if any(x in q for x in ["open youtube", "youtube khol", "youtube kholo"]):
        speak("Opening YouTube.")
        webbrowser.open("https://www.youtube.com")
        return

    if any(x in q for x in ["open google", "google khol", "google kholo"]):
        speak("Opening Google.")
        webbrowser.open("https://www.google.com")
        return

    if q.startswith("search ") or q.startswith("search for "):
        # example: "search python tutorials"
        terms = q.replace("search for ", "").replace("search ", "")
        speak(f"Searching Google for {terms}")
        webbrowser.open(f"https://www.google.com/search?q={terms.replace(' ', '+')}")
        return

    if any(x in q for x in ["exit", "quit", "bye", "stop", "close"]):
        speak("Theek hai. Bye! Good luck.")
        time.sleep(0.3)
        sys.exit(0)

    # fallback
    speak("Maaf kijiye, main woh command samajh nahi paya. Aap dobara bol sakte hain ya 'search' bolkar Google me dhoondh sakte hain.")

def main_loop():
    speak("Voice assistant tayaar hai. Kuch bolo.")
    while True:
        q = listen()
        handle_query(q)

if __name__ == "__main__":
    try:
        main_loop()
    except KeyboardInterrupt:
        speak("Assistant band kiya ja raha hai. Bye.")
        
