# Research: sources/bpf-next/sound/drivers/pcsp/pcsp.h

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/pcsp/pcsp.h`
Purpose: internal constants, timing formulas, and shared state for the PC speaker driver.

Key symbols/config: PIT/divider/rate/period macros (`CALC_DIV`, `PCSP_PERIOD_NS`, etc.); `struct snd_pcsp` holds card/pcm/input/timer/runtime state; externs for timer callback, sync stop, PCM, and mixer constructors.

Dependencies: hrtimer, PIT/i8253 constants, ALSA forward declarations.

Integration role: common contract between probe/input/PCM/mixer pieces.

Risks/study notes: timing math is tightly tied to PIT behavior and the selected “treble” divider; the single exported `pcsp_chip` reinforces the global singleton model.
