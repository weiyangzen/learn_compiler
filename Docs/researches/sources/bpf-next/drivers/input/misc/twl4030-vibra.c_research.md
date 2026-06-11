# Research: sources/bpf-next/drivers/input/misc/twl4030-vibra.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/twl4030-vibra.c`
TWL4030 vibrator driver using the audio/vibra registers and TWL audio resource management, exposed as memless `FF_RUMBLE`. Important pieces are `struct vibra_info`, `vibra_play()` magnitude/direction extraction, `vibra_play_work()`, and resource helpers `vibra_enable()` / `vibra_disable()`; `coexist` prevents use when a codec child implies audio routing conflicts. Dependencies are TWL I2C/audio APIs, OF child-node discovery, workqueues, and input FF. Integration-wise this is tightly coupled to the TWL audio block; the coexistence check and shared LED/PWM hardware are the main hardware-policy subtleties.
