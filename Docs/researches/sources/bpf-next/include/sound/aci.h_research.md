# Research: sources/bpf-next/include/sound/aci.h

Source group: `group-003849-07ee5c21b9c5`
Grouped report: `Docs/researches/groups/group-003849-07ee5c21b9c5_research.md`

## `sources/bpf-next/include/sound/aci.h`
Header for the miro ACI control interface, exposing register offsets, command IDs, mixer get/set command numbers, `struct snd_miro_aci`, and the small public API `snd_aci_cmd()` / `snd_aci_get_aci()`. It integrates legacy board-specific mixer/tuner control on top of ALSA card objects and a mutexed command path; risk is protocol fragility since magic command values, left/right register offsets, and timeout semantics (`ACI_MINTIME`) are encoded as constants with little type safety.
