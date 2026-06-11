# Research: sources/bpf-next/sound/drivers/pcsp/pcsp.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/pcsp/pcsp.c`
Purpose: top-level platform-driver/card setup for the PC speaker ALSA driver.

Key symbols/config: module params `index`, `id`, `enable`, `nopcm`; global singleton `struct snd_pcsp pcsp_chip`; `snd_pcsp_create()` derives timer/divider capability from `hrtimer_resolution` and `loops_per_jiffy`; probe path wires input-beeper support and optionally PCM/mixer registration.

Dependencies: platform driver model, ALSA card APIs, hrtimer setup, PC speaker input helper, PCM/mixer helpers from sibling files.

Integration role: owns driver initialization/shutdown/suspend, card metadata, and the policy that falls back to beep-only (`nopcm`) mode on poor timer resolution.

Risks/study notes: singleton design rejects any `devnum != 0`; PCM capability depends on timing quality and can be disabled at runtime; cleanup only stops ongoing sound and relies on managed card/device lifetimes elsewhere.
