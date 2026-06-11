# Research: sources/bpf-next/drivers/media/radio/radio-isa.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-isa.c`
- Purpose: generic framework that provides V4L2 device/control/ioctl scaffolding for many ISA radio boards, leaving only hardware-specific ops to child drivers.
- Important symbols/deps: query/tuner/frequency/control handlers, `radio_isa_common_probe/remove()`, `radio_isa_probe/remove()`, optional PnP probe/remove, shared frequency range constants, and control clustering for mute+volume. Consumes `struct radio_isa_driver`/`radio_isa_ops` from `radio-isa.h`.
- Integration/risk/study notes: centralizes resource requests, V4L2 registration, standard controls, and initial tuning. Risks are framework-wide behavior choices such as fixed FM band limits, default stereo assumptions, and freeing `isa` on many failure paths, which child drivers must match.
