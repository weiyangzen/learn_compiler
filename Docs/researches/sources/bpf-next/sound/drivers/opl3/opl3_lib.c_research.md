# Research: sources/bpf-next/sound/drivers/opl3/opl3_lib.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_lib.c`
Purpose: low-level OPL2/OPL3/OPL4 FM chip support: register writes, hardware detection, timer objects, interrupt dispatch, object creation, hwdep creation, and core initialization.

Key symbols/config: `snd_opl2_command()` vs `snd_opl3_command()` implement timing-sensitive register writes; `snd_opl3_detect()` probes chip/timer behavior and resolves hardware type; timer helpers create ALSA `snd_timer` devices; `snd_opl3_create()`, `snd_opl3_init()`, `snd_opl3_hwdep_new()` are the main exported constructors.

Dependencies: direct port I/O, ALSA card/device/timer/hwdep/seq-device APIs, `opl3_voice.h` for synth-facing helpers.

Integration role: foundational library used by OPL3 devices directly and by OPL4, which embeds an OPL3 FM block; also provides the interrupt entry point `snd_opl3_interrupt()` for callers that wire chip IRQs.

Risks/study notes: detection mutates timer/test registers as part of probing; hardware classes `OPL3_HW_OPL3_SV`, `..._CS`, `..._FM801` bypass detection and timers; resource ownership is split between `snd_device_new()` lifecycle and optional I/O-port reservation.
