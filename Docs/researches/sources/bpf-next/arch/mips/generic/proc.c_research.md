# Research: sources/bpf-next/arch/mips/generic/proc.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/proc.c`
Purpose: generic `get_system_type()` from device tree. Key symbols: global `system_type`, `get_system_type()`. Dependencies/integration: first returns pre-set `system_type`, otherwise falls back to DT `model` then first `compatible` string. Study note: this is the default proc/cpuinfo board string for generic DT machines.
