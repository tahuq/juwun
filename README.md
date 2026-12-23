# juwun

Audio loudness checker tool: juwun measures your recordings against a delivery target and says which will sound too quiet, too loud or clipped.

## Peaks are not loudness

Two files can both touch full scale while one sounds twice as loud. Listeners react to average energy weighted the way ears hear it, expressed in LUFS. Podcast and streaming services adjust playback to a target, and a file far from it gets turned down or stays faint.

## Usage

```sh
juwun episodes/*.wav --target podcast
```

```
file          integrated  true peak  range   verdict
ep01.wav      -16.2       -1.4       6.1     ok
ep02.wav      -23.8       -6.0       5.8     7.8 dB quiet
ep03.wav      -13.1       +0.6       3.2     loud, clips after encoding
```

## Targets

| Name | Integrated | Peak ceiling |
|---|---|---|
| `podcast` | -16 LUFS | -1 dBTP |
| `broadcast` | -23 LUFS | -1 dBTP |
| `music` | -14 LUFS | -1 dBTP |

Define your own with `--lufs -18 --ceiling -2`.

## Why true peak

Samples can all sit below zero while the reconstructed waveform between them goes above it. Lossy encoders make that worse. The tool oversamples four times to estimate what a player will really produce.

## Install

```sh
cargo install --path juwun
```

WAV and FLAC decode natively. Other formats need to be converted first.

## Flags

- `--fix out/` applies gain to reach the target, limiting only if the ceiling would be crossed.
- `--album` uses one gain for a whole set so that quiet tracks stay quiet relative to loud ones.
- `--graph` draws loudness over time in the terminal.
- `--silence 3` reports gaps longer than three seconds.

## Exit codes

0 all within one unit of target, 1 some files outside it, 2 decode failure.

## Caveats

Gain fixes level and nothing else. Uneven volume between two speakers needs compression or manual edits before measuring, and a large range figure is the clue. Heavy limiting to hit a loud target flattens speech and tires listeners. Recording noise comes up along with everything else when you add gain, so capture at a sensible level and treat the room first. Measurements on clips shorter than about three seconds are unreliable and marked as such.

## A workflow for a regular show

Record each voice on its own track, edit, mix, then measure the mix. Apply the fix as the very last step, after noise reduction and equalisation, because any processing done later moves the numbers again. Keep the unadjusted master so a different target can be produced without stacking gain on gain.

Intro music often arrives much hotter than speech. Match it by ear to the voices first, since a single figure for the whole episode cannot reveal that the first ten seconds are painful on headphones. The graph makes that jump easy to spot.

Write the target you chose into the project notes, so every episode, guest edit and rerelease is finished to the same figure. Consistency across a feed matters more to listeners than the exact number you settle on.

Listen to the result once before you publish it.
