# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t01_mov.s

Source group: `group-000380-3976d1b0c5ce`
Grouped report: `Docs/researches/groups/group-000380-3976d1b0c5ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t01_mov.s`
- Purpose: exhaustive H8/300SX `mov`-family encoding corpus for the disassembler tests. The file enumerates byte/word/long transfers across register, memory, immediate, absolute, indexed, and auto-inc/dec forms, with the expected machine code written as trailing comments.
- Important symbols/configuration: `.h8300sx` selects the H8/300SX ISA variant; `_start` is the single entry label; `label` is a local target for `movsd.b`; `.section .note.GNU-stack,"",@progbits` keeps the object non-executable-stack clean.
- Important instruction coverage: `mov.b`, `mov.w`, `mov.l`; short immediates like `:3`/`:4` and wider `:8`/`:16`/`:32`; absolute `@addr:8/:16/:32`; register indirect `@erN`; indexed `@(disp,erN)` and index-register forms `rNl.b`, `rN.w`, `erN.l`; stack/multi-register forms `ldm`/`stm`; EEPROM and block-move related `eepmov.b`, `eepmov.w`, `movmd.*`, `movsd.b`; plus port-transfer style `movtpe.b` and `movfpe.b`.
- Dependencies/integration role: depends on GNU assembler H8 syntax and on the GDB/binutils H8 opcode tables matching these byte strings. In the testsuite, this acts as a golden input for disassembly/encoding verification rather than executable program logic.
- Risks: the file is hand-maintained and extremely repetitive, so copy/paste drift is the main failure mode; comment opcodes are the real oracle, so any assembler syntax update or opcode-table change can desynchronize expectations; coverage is broad for encoding shape but weak for semantic/runtime behavior.
- Study notes: useful as a map of H8 operand encoding families. Patterns are grouped by data width, then by source/destination addressing mode. The tail section is especially valuable because it covers rarer ABI/tooling-relevant mnemonics (`ldm`, `stm`, `eepmov`, `movmd`, `movsd`) that often break disassemblers first.
