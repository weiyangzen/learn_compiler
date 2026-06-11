# Research: sources/bpf-next/include/dt-bindings/mfd/arizona.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/arizona.h`
Purpose: binding constants for Cirrus/Wolfson Arizona MFD devices, mostly GPIO muxing and audio-related configuration. Important symbols: `ARIZONA_GP_FN_*` function IDs, `ARIZONA_GPN_*` GPIO config bits, shortcut configs like `ARIZONA_GP_INPUT`, plus mic detect, accessory detect, and bias/input mode enums. Dependencies/integration: shared by DTS for codec/MFD nodes and Arizona drivers that parse GPIO, mic, and clocking properties. Risks/study notes: several values are bitfields meant to be ORed with function IDs, so consumers must distinguish pure enums from composable masks.
