# Research: sources/binutils-gdb/include/opcode/vax.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/opcode/vax.h`
- Purpose: static VAX mnemonic-to-encoding table for assembler/disassembler consumers in GDB/GAS.
- Important symbols: `struct vot_wot` stores operand-pattern string plus opcode; `struct vot` maps lowercase mnemonic to that payload; `votstrs[]` is the full table terminated by `{"", {"", 0}}`.
- Encoding model: `args` strings compactly encode operand access/type patterns (`r`, `w`, `m`, `a`, `b`, `w`, `l`, `q`, `f`, `d`, `g`, `h`, etc.); `code` is `vax_opcodeT` and may exceed 8 bits for extended opcodes like `0x40fd`.
- Integration role: meant to be included directly by code that defines/overrides `vax_opcodeT`; macro aliases (`vot_how`, `vot_code`, etc.) support older naming conventions.
- Risks/study notes: the operand mini-language is undocumented here, so correct use depends on external parser logic; many aliases share opcode values; “undefined opcodes” are left as gaps/comments, so consumers must not assume numeric continuity.
