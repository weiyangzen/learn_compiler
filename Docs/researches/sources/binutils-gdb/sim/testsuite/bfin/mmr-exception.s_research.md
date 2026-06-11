# Research: sources/binutils-gdb/sim/testsuite/bfin/mmr-exception.s

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/mmr-exception.s`
- Purpose/integration: exception-path regression for invalid MMR access handled from a lower-priority event vector in operating-mode sim.
- Key mechanics: writes handler addresses into EVT table at `0xFFE02000`, raises IVG9, triggers an invalid MMR store at `0xFFEE0000`, and verifies `SEQSTAT` low byte plus `RETX`.
- Risks/study notes: this is a control-flow/privilege test more than a math test; exact handler return bookkeeping is the critical surface.
