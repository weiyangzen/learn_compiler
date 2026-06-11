# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t05_cmp.s

Source group: `group-000225-832078e9c651`
Grouped report: `Docs/researches/groups/group-000225-832078e9c651_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t05_cmp.s`
- Purpose: encoding test for H8/300SX `cmp` instructions, mirroring the operand-space style of `t04_sub.s` but for comparison rather than subtraction.
- Important symbols/configuration: same test skeleton as the other files: `.h8300sx`, `.text`, `_start`, `.end`. Visible operand families include byte/word/long compares, immediate-to-register/memory, register-to-memory, memory-to-register, and dense coverage of indirect, displacement, indexed, and absolute addressing.
- Dependencies: relies on GAS’s H8 backend accepting compare forms such as memory-to-memory and correctly choosing encodings for 16-bit vs 32-bit displacement/index forms. The hex comments are the ABI-relevant oracle.
- Integration role: regression coverage for `cmp` encoding tables and operand parsing, especially because `cmp` often shares encoder structure with arithmetic/logical ops but uses different opcode fields.
- Risks: because the structure closely parallels `sub`, maintenance mistakes can propagate by bulk editing. There is no visible assertion about flags or runtime semantics, only emitted bytes. The file also lacks explicit annotations about why certain forms exist, so future maintainers must infer the coverage plan from the pattern.
- Study notes: compare this file side-by-side with `t04_sub.s`; many rows differ only in the opcode nibble and expected hex suffixes. That makes it a good reference for understanding how the assembler reuses addressing encoders across arithmetic families while swapping opcode-class bits.
