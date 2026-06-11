# Research: sources/bpf-next/include/pcmcia/cisreg.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/pcmcia/cisreg.h`

- Purpose: constants for PCMCIA/CardBus CIS register offsets and bitfields.
- Important symbols/configuration: `CISREG_*` offsets, `COR_*`, `CCSR_*`, `PRR_*`, `SCR_*`, `ESR_*`, CardBus function register offsets/flags, and Zoomed Video indirect-addressing register definitions.
- Dependencies: card configuration code interpreting CIS register blocks.
- Integration role: shared low-level register vocabulary for PCMCIA socket/card drivers.
- Risks/study notes: purely numeric definitions, but register semantics are hardware-facing and bit-exact.
