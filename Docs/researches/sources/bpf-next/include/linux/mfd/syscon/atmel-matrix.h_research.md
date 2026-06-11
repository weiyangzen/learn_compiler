# Research: sources/bpf-next/include/linux/mfd/syscon/atmel-matrix.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/syscon/atmel-matrix.h`
Atmel MATRIX/EBI syscon register and bit definitions spanning several SoC families, plus helpers for master/slave config and chip-select assignment fields. Integration role is board/SoC setup for bus arbitration, TCM sizing, DDR/EBI configuration, USB pull-up, and IO voltage selection. Risk is family-specific register offsets: macros are grouped per SoC, so code must not mix offset bases across generations.
