# Research: sources/bpf-next/drivers/gpib/include/nec7210_registers.h

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/include/nec7210_registers.h`
Register numbers, bit definitions, auxiliary commands, and chip variants for the NEC7210 family and close relatives. This is the hardware vocabulary used heavily by `nec7210.c` and board-specific wrappers. Risks are mostly interpretation risks: several register numbers alias depending on read/write mode, and AUX commands mix “set/clear” and “immediate execute” semantics.
