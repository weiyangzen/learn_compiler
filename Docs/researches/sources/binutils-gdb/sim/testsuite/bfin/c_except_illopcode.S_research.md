# Research: sources/binutils-gdb/sim/testsuite/bfin/c_except_illopcode.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_except_illopcode.S`
- Purpose: operating-environment exception test for illegal opcodes in supervisor/user flow.
- Key items: `# sim: --environment operating`, EVT3 is written at `0xFFE0200C`, raw `.dd 0xFFFFFFFF` words provoke exceptions, and `exception_handler` advances `RETX` by `4`.
- Integration/risk/study: good check of exception-vector plumbing and illegal-instruction restart semantics; it relies on raw opcodes and direct MMR writes, so it is simulator-model sensitive.
