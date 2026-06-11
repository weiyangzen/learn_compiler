# Research: sources/binutils-gdb/sim/testsuite/h8300/jmp.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/jmp.s`
- Purpose/integration: control-flow test for `jmp` forms: `@@aa:8` and vector/VBR jump on `h8sx`, common `@aa:24`, register-indirect on nonzero `sim_cpu`, and `@aa:32` on `h8sx`.
- Important symbols/deps: `.data` `vector_area` backs the VBR case; direct opcode emission (`.word 0x5908` + `.long`) is used to prevent relaxing for the 32-bit absolute form.
- Risks/study notes: useful for assembler/linker encoding behavior because jump targets are validated by falling into labeled continuations; the VBR-changing block is architecture-stateful and verifies `stc.l vbr, er0` afterward.
