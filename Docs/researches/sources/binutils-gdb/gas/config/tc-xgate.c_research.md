# Research: sources/binutils-gdb/gas/config/tc-xgate.c

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-xgate.c`

- Purpose: assembler backend for Freescale XGATE. It parses mnemonics/operands, selects an opcode variant by operand shape, expands macro instructions, emits machine words, and handles XGATE-specific relocations/ELF flags.
- Important symbols/config:
  - Target state includes opcode hash `xgate_hash`, selected architecture variant `current_architecture`, ABI flags `elf_flags`, and several assembly-time flags (`fixup_required`, `autoHiLo`, syntax/printing flags).
  - Operand model:
    - `register_id` covers `r0`-`r7`, `pc`, `ccr`.
    - `op_modifiers` covers post-increment, pre-decrement, `%hi`, `%lo`.
    - `s_operand` carries parsed expression, register, and modifier.
  - Command-line options:
    - `-m v1|v2|v3` selects architecture.
    - `--mshort/--mlong` and `--mshort-double/--mlong-double` toggle ELF ABI flags.
    - Debugging helpers print syntax/opcodes or generate examples.
- Core assembly flow:
  - `md_begin` copies and sorts `xgate_opcodes`, groups identical mnemonic names into `xgate_opcode_handle`, and hashes handles by mnemonic.
  - `md_assemble` extracts the mnemonic, parses up to three operands, picks a matching opcode form via `xgate_find_match`, then either assembles one instruction or expands a macro opcode into multiple real instructions.
  - `xgate_scan_operands` allocates output bytes, computes available operand bit positions from the opcode format, parses operands against constraint characters, inserts operand bits, and writes final instruction bytes.
- Parsing and matching:
  - `xgate_get_operands` recognizes optional `#`, modifiers, registers, and expressions.
  - `xgate_find_match` is heavily constraint-driven, mapping operand count/register kinds to strings like `XGATE_OP_DYA`, `XGATE_OP_IMM16`, `XGATE_OP_IDR`, etc. from `opcode/xgate.h`.
  - `xgate_parse_operand` interprets constraint characters:
    - `r`, `+`, `c`, `p` for registers/forms.
    - `iN` for immediates with constant folding or relocation creation.
    - `b9` / `ba` for PC-relative branches.
- Relocations and fixups:
  - `md_apply_fix` knows many XGATE-specific relocation encodings: 9/10-bit PC-relative branches, hi/lo immediates, 3/4/5-bit immediates, plus generic 8/16/32-bit writes.
  - `tc_gen_reloc` defaults zero relocation type to `BFD_RELOC_16`, and special-cases `BFD_RELOC_VTABLE_ENTRY` by storing the vtable index in `reloc->address`.
  - `tc_xgate_force_relocation` preserves `BFD_RELOC_XGATE_RL_GROUP`; `tc_xgate_fix_adjustable` keeps several relocations symbol-based for linker relaxation/vtable correctness.
  - `xgate_frob_symbol` marks ELF symbols as XGATE-owned via `st_target_internal = 1`.
  - `xgate_elf_final_processing` writes final ELF ABI/machine flags.
- Dependencies/integration role:
  - Depends on `opcode/xgate.h` for opcode tables/constraint strings and `elf/xgate.h` for ABI/reloc flags.
  - Uses standard GAS/BFD services for expression parsing, fixup creation, frag emission, relocation lookup, and DWARF instruction markers.
- Risks:
  - `MAX_OPCODES 0x05` caps number of opcode variants per mnemonic; if the opcode table grows beyond that for one mnemonic, storage would overflow silently.
  - Macro expansion relies on semicolon-separated sub-opcodes embedded in `constraints`; this is compact but brittle and hard to validate.
  - Endianness handling is subtle: some paths use `bfd_putl16`, others `number_to_chars_bigendian`/`bfd_putb16`; correctness depends on instruction format expectations.
  - `md_convert_frag` is unimplemented and aborts; any future machine-dependent frag conversion path would currently fail.
- Study notes:
  - This backend is custom parser/encoder code, not CGEN-driven.
  - The opcode “constraint language” is the real specification surface; understanding `opcode/xgate.h` is essential to follow assembly semantics.
