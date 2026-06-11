# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/unwind-ok.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/unwind-ok.s`
Purpose: positive unwind coverage for full and simple procedures, including personality/handler data, frame descriptions, save/spill forms, state labels, and alternating `.body`/`.prologue` directives. Dependencies/integration: encodes legal uses of `.save.*`, `.spillreg*`, `.spillsp*`, `.spillpsp*`, `.restore`, `.fframe`, `.vframe`, `.vframesp`, `.savepsp`, and `.unwabi`. Risks/study notes: this is the main visible reference for acceptable unwind syntax; repeated no-op padding is there to satisfy slot/count encoding requirements.
