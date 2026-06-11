# Research: sources/bpf-next/drivers/gpib/include/gpib_cmd.h

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/include/gpib_cmd.h`
Encodes IEEE-488/GPIB command bytes and address helpers: `MLA`, `MTA`, `MSA`, command-group predicates, and address equality/restriction helpers. It is pure protocol vocabulary used by controller implementations and the common layer. Study note: several values intentionally overlap by command-group context (`SAD`/`PPE`), so decoding must use the helper predicates rather than raw value equality.
