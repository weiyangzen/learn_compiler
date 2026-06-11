# Research: sources/bpf-next/sound/drivers/pcsp/pcsp_input.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/pcsp/pcsp_input.c`
Purpose: integrates the legacy PC speaker as an input “beeper” device, handling `EV_SND` bell/tone requests.

Key symbols/config: low-level `pcspkr_do_sound()` programs PIT channel 2 and port `0x61`; `pcspkr_input_event()` maps `SND_BELL`/`SND_TONE` to PIT counts; `pcspkr_input_init()` allocates/registers the input device.

Dependencies: input subsystem, raw port I/O, global `pcsp_chip`, `i8253_lock`.

Integration role: lets non-PCM clients use the same hardware for simple beeps when PCM playback is inactive.

Risks/study notes: events are ignored while PCM timer playback is active or `pcsp_chip.pcspkr` is false; only `EV_SND` bell/tone are supported.
