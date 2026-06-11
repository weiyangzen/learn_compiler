# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t05_cmp.s

Source group: `group-000381-c428cab5f76c`
Grouped report: `Docs/researches/groups/group-000381-c428cab5f76c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t05_cmp.s`

This is an H8/300SX disassembly corpus for `cmp` encodings, not an executable program in any meaningful sense. It defines `_start`, sets `.h8300sx`, emits a long matrix of `cmp.b`, `cmp.w`, and `cmp.l` forms, and ends with `.note.GNU-stack`. The trailing `;...` comments are the expected instruction bytes, so the file doubles as source and encoding oracle.

Important symbols/configuration:
- `_start` is the only global symbol.
- `.h8300sx` selects the ISA variant under test.
- Size suffixes and operand forms cover register, immediate, memory, memory-to-register, register-to-memory, and memory-to-memory compares.
- Addressing coverage is extensive: `@erN`, `@erN+`, `@-erN`, `@+erN`, `@erN-`, small displacement forms like `@(3:2,er1)` / `@(6:2,er1)` / `@(0xc:2,er1)`, 16-bit and 32-bit displacements, absolute `@...:16` / `@...:32`, and indexed forms via `r2l.b`, `r2.w`, `er2.l`.

Dependencies/integration role:
- Depends on GNU assembler H8 syntax and the GDB/binutils disassembler test harness interpreting the source plus expected encodings.
- Serves as a regression matrix for operand decoding, operand order, width selection, and pretty-printing of H8/300SX compare instructions.

Risks:
- The file is almost entirely hand-enumerated permutations, so copy/paste or comment-byte drift is the main failure mode.
- Coverage is broad but still limited to visible forms; there is no runtime validation of flags or semantics, only encoding/disassembly agreement.
- Minor formatting inconsistencies around spacing make visual review harder.

Study notes:
- The file is organized by operand width, then by source/destination addressing families.
- `cmp.b`/`cmp.w`/`cmp.l` use the same addressing vocabulary, which makes this file useful for spotting encoding prefixes that change only with size.
- Small immediates like `#0x7:3` and small displacements like `3:2` are explicitly tested, suggesting the disassembler must preserve compact literal syntax, not just normalized numeric values.
