# Research: sources/bpf-next/drivers/parport/multiface.h

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/multiface.h`
- Purpose: small header defining register-base offsets for Multiface-related hardware.
- Important symbols/config:
  `DUARTBASE`, `PITBASE`, `ROMBASE`, `PIABASE`, and `PIA_REG_PADWIDTH`.
- Dependencies:
  none visible beyond inclusion by driver code elsewhere.
- Integration role: hardware layout constants for specific multi-function parallel/serial boards.
- Risks:
  no typing or access helpers here; consumers must interpret offsets correctly.
- Study notes:
  this is purely declarative and contains no behavior.
