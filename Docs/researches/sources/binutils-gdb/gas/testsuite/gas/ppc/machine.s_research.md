# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/machine.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/machine.s`
Purpose: tests `.machine` push/pop/switch behavior. Symbols/config: starts in `"403"`, pushes to `"booke"`, sets `Any`, emits `rfci/attn/sc/rfsvc/tlbiel`, then pops. Integration role: validates CPU-mode scoping and opcode availability changes across nested `.machine` directives. Risks/study: good small example of mode stack semantics.
