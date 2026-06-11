# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-nops.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-nops.s`
Purpose: rich coverage for explicit NOP encodings and `.insn` construction. Important items: `{disp8}/{disp32}` pseudo-prefixes, register-register `0F 19..1F` forms, SIB with `%riz`, and mnemonic aliases like `nopq/nopl/nopw` on regs and memory. Integration role: encoding selection and disassembly-friendly NOP generation. Risks/study notes: one of the best reference files for GAS’s custom NOP machinery.
