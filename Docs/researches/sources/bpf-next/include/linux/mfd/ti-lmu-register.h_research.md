# Research: sources/bpf-next/include/linux/mfd/ti-lmu-register.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/ti-lmu-register.h`
Register map and field definitions for multiple TI LMU devices (`LM3631`, `LM3632`, `LM3633`, `LM3695`, `LM36274`). Important patterns are per-chip max-register constants, backlight mode/current/brightness fields, bias regulator control bits, and fault/monitor registers. Integration role is table-driven support across related chips; risk is name similarity across parts despite different register layouts.
