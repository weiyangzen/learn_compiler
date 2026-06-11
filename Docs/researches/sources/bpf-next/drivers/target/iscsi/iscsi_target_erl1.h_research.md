# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_erl1.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl1.h`
- Purpose: declares ERL1 recovery, OOO command, and DataOUT timer APIs.
- Important symbols: payload dump, recovery-datain builders, SNACK handlers, `iscsit_execute_cmd()`, OOO queue functions, timeout handlers.
- Dependencies: opaque connection/session/command/PDU/recovery structs and `itt_t`.
- Integration role: interface layer for receive path, timers, and higher recovery logic.
- Risks: API surface is broad and stateful; ordering requirements are implicit in implementation.
- Study notes: good checklist for ERL1 feature coverage.
