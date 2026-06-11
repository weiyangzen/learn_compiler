# Research: sources/bpf-next/drivers/input/misc/arizona-haptics.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/arizona-haptics.c`
- Purpose: memless force-feedback haptics driver for Arizona MFD audio devices.
- Important symbols: `struct arizona_haptics`, async worker `arizona_haptics_work()`, `arizona_haptics_play()`, and `input_ff_create_memless()`.
- Dependencies: Arizona MFD core, regmap, ASoC DAPM.
- Integration role: scales rumble magnitude into a chip intensity byte, updates haptics registers, and enables/disables the `"HAPTICS"` DAPM pin.
- Risks: operation depends on `arizona->dapm` existing; no explicit state machine beyond a queued work item, so the last queued intensity wins.
- Study notes: `hap_act` changes the magnitude mapping and uses `effect->direction` to bias actuator drive.
