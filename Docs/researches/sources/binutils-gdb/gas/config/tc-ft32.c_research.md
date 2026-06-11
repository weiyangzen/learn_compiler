# Research: sources/binutils-gdb/gas/config/tc-ft32.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-ft32.c`
- Purpose: non-CGEN FT32 assembler backend with hand-coded opcode parsing, target relocations, and linker-relaxation support.
- Important symbols/config: `norelax`, `opcode_hash_control`, `pending_reloc`, `ft32_opc_info`, condition-code parser, register parser, and reloc types `BFD_RELOC_FT32_{10,15,17,18,20,RELAX,DIFF32}`.
- Dependencies/integration: uses `opcode/ft32.h`, GAS expressions/fixups, linker-relaxation globals (`linkrelax`), and BFD relocation export via `tc_gen_reloc`.
- Core behavior: `md_begin` hashes opcode metadata and enables `linkrelax` unless disabled by `--no-relax`. `md_assemble` parses opcode width suffixes, register operands (`$rN`, `$sp`, `$cc`, `$fp`), condition mnemonics, immediates, and attaches fixups for field-coded operands. If an instruction can be shortened and no fixed relocation blocks it, it emits a `BFD_RELOC_FT32_RELAX` marker. `md_apply_fix` also rewrites same-section subtraction expressions into `BFD_RELOC_FT32_DIFF32` when relaxation is active.
- Risks/study notes: all encoding is manual bitfield parsing and patching; relocation field writes depend on custom little-endian `md_chars_to_number`; subtraction/relax interaction is subtle and section-sensitive; `pending_reloc` appears only as a sanity check in the visible code.
