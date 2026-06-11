# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t10_and.s

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t10_and.s`
Purpose: exhaustive H8/300SX disassembly corpus for `and` encodings across byte/word/long widths. It enumerates immediate, register, absolute, register-indirect, pre/post inc/dec, 16/32-bit displacement, and memory-to-memory forms, with expected machine-code bytes in comments.
Important symbols/configuration: `.h8300sx`, `_start`, and the comment-side golden encodings are the real test oracle. Dependencies/integration: consumed by GDB disassembler tests; it implicitly depends on GAS accepting H8/300SX syntax exactly as written. Risks/study notes: extremely pattern-dense and hand-maintained, so copy/paste drift between mnemonic, operand mode, and hex comment is the main failure mode; useful as a coverage map for operand addressing classes and size-specific opcode prefixes.
