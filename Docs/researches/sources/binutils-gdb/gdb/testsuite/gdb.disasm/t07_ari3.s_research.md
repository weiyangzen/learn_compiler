# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t07_ari3.s

Source group: `group-000381-c428cab5f76c`
Grouped report: `Docs/researches/groups/group-000381-c428cab5f76c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t07_ari3.s`

This file covers unary arithmetic/data-conversion instructions for H8/300SX: `neg`, `tas`, `extu`, and `exts`. It again defines `_start`, selects `.h8300sx`, and uses comment-side hex encodings as the expected disassembly target.

Important symbols/configuration:
- `_start` and `.h8300sx` are the only structural elements besides the instruction stream.
- `neg.b`, `neg.w`, `neg.l` are tested over register, register-indirect, post/pre increment/decrement, indexed, and absolute memory forms.
- `tas` appears once as `tas @er1`, indicating this file also validates singleton mnemonics, not just matrices.
- `extu.w`, `extu.l`, `exts.w`, `exts.l` are tested on registers and the same rich memory-addressing set.
- The visible `extu.l #2,...` and `exts.l #2,...` forms are notable: the assembler/disassembler must preserve that immediate-like qualifier exactly.

Dependencies/integration role:
- Depends on the same assembler/disassembler path as the rest of `gdb.disasm`.
- Complements the broader arithmetic files by testing unary operations and sign/zero-extension spellings, which are easy places for printer regressions.

Risks:
- `extu`/`exts` forms are visually similar and rely on exact suffix and immediate-qualifier rendering.
- `tas` has only one instance here, so it validates presence/encoding but not operand-matrix breadth.
- Because the file is encoding-driven, it does not verify architectural side effects such as flags or atomicity expectations.

Study notes:
- The file mirrors the addressing progression used elsewhere in the testsuite, making it useful for comparing how unary opcodes reuse the same EA encoding families.
- Absolute byte-address form `@0xffffff12:8` is included for `neg.b`, which is a useful reminder that 8-bit absolute notation is part of the syntax surface being tested.
- The long-form encodings visibly introduce extra prefixes; those prefixes are often the first thing to check when a disassembly regression appears.
