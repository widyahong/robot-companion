# Eyelyn

A little robot face that keeps you company. Black screen, two flat white eyes, no buttons to learn.
It notices your touch, your voice, the light in the room and how you hold it, and slowly gets to know you.

One HTML file. No libraries, no build step, no server, no external requests.

## Run it

Open `index.html` in any modern browser. That is all.

For the best result put a phone, tablet or an old laptop on your desk, go fullscreen and let it sit.

Microphone, camera and motion sensors need `https`, `localhost` or a local file.

## What it reacts to

| Input | Reaction |
|---|---|
| Mouse, finger, pen | The eyes follow it. Tap, double tap, hold (it purrs), tickle, poke an eye, swipe, pinch |
| Keyboard | Typing makes it focus, Enter nods, arrows look around |
| Time and date | Greets by time of day, special dates, Friday evening, moon phase, Hijri date, seasons |
| Device | Battery, charger, network, tab visibility, window moves, copy and paste, gamepad |
| Motion sensors | Tilt moves the eyes, shake makes it dizzy, free fall scares it, being picked up or rocked |
| Microphone (optional) | Clap, snap, loud bang, a voice talking, steady noise, too much noise |
| Camera (optional) | Eyes follow movement, lights off and on, peekaboo, says hi when someone arrives |
| Nothing at all | It gets sleepy, falls asleep and shows a dim clock that drifts so no pixel burns in |

There are 19 expressions, a small emoji layer and optional captions.

## The menu

Open it with the **Escape key**, a **right click** or a **two-finger tap**. It is the first thing you see
when Eyelyn starts, and the greeting plays when you close it. While it is open the face is paused.

It has Sound, Haptics, Mic, Cam, Save memory, Load memory, Forget me, Fullscreen, Rotate, Info, Debug, Close and one button for every
expression. Everything is reachable from the menu, so there are no hidden letter or number shortcuts.

## Getting used to things

The more often the same kind of sound or movement comes, the less Eyelyn cares. Each kind (clap, voice, bang,
too loud, light change, person arrived) has a level that grows with every reaction and falls by 1 every 30
seconds. Below 1 the reaction is full, from 1 it is soft (shorter, no emoji, caption or sound), from 2.5 it
ignores it and does not even wake up. After some quiet it reacts fully again. A calm personality gets used to
things faster, a lively one slower. The debug screen shows the levels.

## Memory

Eyelyn keeps a small memory in your browser (`localStorage`, key `evelyn.memory`). It is used to change how
it reacts, not only what it says:

- **Habits.** It learns the hours you usually show up. At those hours it stays awake longer, at hours you
  never come it dozes off sooner. It says things like "Right on time" or "Up late today?".
- **Bond.** Days together and pets make it closer. Friends purr sooner and show hearts. After a few days away, friends are sad first, then happy to see you.
- **Favorites.** It counts which expressions your inputs cause and shows your favorites when it glances around.
- **Emoji from data.** Streak, pets, time together, the weekday, your usual hour and your bond each add their
  own emoji, so it feels less random the longer you know each other.
- **Milestones.** One hour together, 100 pets, one week, one year, and so on.
- **Mood.** A number that rises with petting and visits and falls with repeated taps that annoy it or
  make it dizzy, a shake and long absences (loud noises do not change it), then slowly drifts back to normal
  (half-life 6 hours). Every change shows a green up arrow or a red down arrow and the number in the top left corner. A cheerful Eyelyn shows happy on its own
  and gets brighter emoji, a gloomy one shows sad or tired and rain clouds.
- **Personality.** After enough inputs, the kind you give most decides how it leans. Touch and clicks make it
  warm (more hearts), voice, motion and camera make it lively (more wow and wink, party emoji), the keyboard
  makes it calm (it often just keeps looking around, coffee and book emoji).
- **Dreams.** While it sleeps, now and then an emoji of what you do most often floats up.

Everything stays on your device. **Save memory** in the menu downloads it as `eyelyn-memory.json` and
**Load memory** reads such a file back, for example on another device. The **Forget me** button (tap twice)
erases it all.

## Privacy

- Nothing is ever sent anywhere. There are no network requests.
- Microphone and camera are **off by default** and only start from their menu buttons. Nothing is recorded,
  stored or uploaded. Audio and video are analysed live (volume bands, brightness and pixel differences) and
  thrown away.
- The microphone does not recognize speech or people. It only tells a voice-like sound from a clap or noise.
- The camera does not recognize faces or people. It only sees movement and light.
- Sound and vibration are **off by default**.

## Tuning

Add parameters to the address, for example `index.html?debug=1&sound=1`.

| Parameter | Meaning |
|---|---|
| `debug=1` | Show the debug screen with every sensor value and the thresholds |
| `captions=0` | No captions |
| `sound=0\|1`, `haptics=1` | Switch sound or vibration on or off |
| `menu=seconds` | How long the menu stays open without a tap (default 15) |
| `micdb`, `miconset`, `micvoice`, `micswap=1` | Microphone sensitivity, clap jump, voice level, swap left and right |
| `camdiff`, `cammotion`, `camdark`, `camlight`, `camcalm`, `camswap=1` | Camera thresholds and mirroring |
| `rotate=0..3` | Rotate the face in quarter turns |
| `season=s\|none` | Southern hemisphere seasons, or no seasons |
| `idle`, `sleep`, `infodelay` | Seconds until sleepy, asleep and the info screen |
| `deadzone`, `tilt=-1\|1`, `palm` | Tilt and touch tuning |

Constants of the same names at the top of the script can be edited too. The long comment at the top of
`index.html` documents every input, every reaction and every parameter.

## For hardware (ESP32 and friends)

Every change of the face goes through one hook, so a microcontroller can mirror it:

```js
face.onChange(ev => console.log(ev));
// {type:'expr', expr:'happy'}   a new expression
// {type:'look', x:-0.3, y:0.1}  gaze, -1 to 1, at most every 60 ms
// {type:'rotate', deg:90}       the face was rotated
```

Other helpers on `window.face`: `set(name, ms)`, `look(x, y)`, `rotate(1)`, `menu(true)`, `daydream()`, `dream()`,
`setPref(name, bool)`, `expressions`, `prefs`, `state`.

A Web Serial connection to a pan motor is sketched in the comment header and is not built in yet.

## Browser support

Any current Chromium, Firefox or Safari. Some signals only exist in some browsers: battery, network type and
device memory are Chromium only, motion sensors need a phone or tablet (iOS asks for permission after the
first tap), vibration works on Android Chrome. Whatever a browser lacks is simply skipped.

## License

MIT License. Copyright (c) 2026 widyahong. See the license text at the top of `index.html`.
