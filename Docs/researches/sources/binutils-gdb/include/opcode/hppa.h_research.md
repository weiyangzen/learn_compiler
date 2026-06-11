# Research: sources/binutils-gdb/include/opcode/hppa.h

Source group: `group-000485-c84ea3dfae07`
Grouped report: `Docs/researches/groups/group-000485-c84ea3dfae07_research.md`

## `sources/binutils-gdb/include/opcode/hppa.h`
- Purpose: PA-RISC opcode database plus a detailed operand/completer mini-language. The file serves both assembler matching and disassembler rendering.
- Important symbols/configuration: `struct pa_opcode { name, match, mask, args, arch, flags; }`; `FLAG_STRICT` for exact matching; the very large `args` DSL documented in comments (`x/b/t` registers, `c*` completers, `?*` conditions, `f*` FP registers, many immediate/displacement forms); `pa_opcodes[]`; `NUMOPCODES`.
- Dependencies/integration: depends on external `enum pa_arch`. The long ordering comment is part of the API contract: mnemonic variants must stay contiguous and ordered by strictness/register-vs-immediate/implicit-addressing rules or the assembler behavior breaks.
- Risks: visible snippet has no full include guard; opcode-table order is semantically significant; the same mnemonic often appears in strict and non-strict or disassembler-only forms, making accidental reordering easy; the operand DSL is dense and stringly-typed.
- Study notes: treat the header as two layers: first learn the `args` language from the comment block, then study `pa_opcodes[]`. Pseudo-instructions (`ldi`, `copy`, `call`, `ret`) are interleaved with architectural opcodes, and some entries exist only so the disassembler can reproduce legacy spellings.
