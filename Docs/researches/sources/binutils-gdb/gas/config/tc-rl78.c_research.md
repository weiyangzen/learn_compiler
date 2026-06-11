# Research: sources/binutils-gdb/gas/config/tc-rl78.c

Source group: `group-000196-0cf0767d0c6d`
Grouped report: `Docs/researches/groups/group-000196-0cf0767d0c6d_research.md`

## `sources/binutils-gdb/gas/config/tc-rl78.c`
Purpose: GAS backend implementation for Renesas RL78 assembly parsing, encoding, fixup generation, ELF flag handling, and branch/link relaxation.

Important symbols/configuration:
- `rl78_bytesT` is the core per-instruction staging buffer: prefix/base/op bytes, up to 2 fixups, up to 2 relax descriptors, link-relax flags, and loop guards (`times_grown/shrank`).
- Emission helpers: `rl78_prefix`, `rl78_base{1,2,3,4}`, `rl78_op`, `rl78_field`, `rl78_relax`, `rl78_linkrelax_*`.
- CLI/ELF controls: `elf_flags`, `md_parse_option`, `rl78_isa_g10/g13/g14`, `rl78_elf_final_processing`, `rl78_float_cons`.
- Operand relocation syntax handled by `md_operand`: `%code(...)`, `%lo16(...)`, `%hi16(...)`, `%hi8(...)`.
- Relaxation pipeline: `rl78_frag_init`, `md_estimate_size_before_relax`, `rl78_relax_frag`, `md_convert_frag`, `rl78_handle_align`.

Dependencies:
- GAS core APIs (`frag_more`, `frag_variant`, `fix_new_exp`, `expression`, `float_cons`, `dwarf2_emit_insn`).
- RL78-specific ELF/BFD reloc definitions from `elf/rl78.h` and `rl78-defs.h`.
- External parser/lexer entry points `rl78_lex_init()` and `rl78_parse()` are assumed to populate `rl78_bytes`.

Integration role:
- Sits between parsed RL78 syntax and emitted ELF relocatable code.
- Encodes instructions, chooses reloc types, preserves relaxation metadata in `fragP->tc_frag_data`, and later rewrites opcode forms during relaxation.
- `tc_gen_reloc` expands abstract BFD relocs into RL78 relocation sequences, including synthetic operator relocs for `%lo/%hi` and symbol differences.

Risks:
- Many fixed-size arrays in `rl78_bytesT` assume parser-side limits; overflow protection is mostly implicit.
- Relaxation logic largely assumes one “primary” relax/fixup (`ri = 0`), so multi-relax/multi-fixup opcodes are fragile.
- `md_convert_frag` mutates reloc size/type/offset in place; incorrect `reloc_adjust` or subtype selection can desynchronize opcode bytes and reloc metadata.
- `%hi/%lo/%code` validation is partial and depends on operand width checks in multiple places (`rl78_op`, `rl78_cons_fix_new`).

Study notes:
- Follow one instruction through `rl78_parse` -> `md_assemble` -> `fix_new_exp` -> relaxation callbacks -> `tc_gen_reloc`.
- The branch relaxation model rewrites short conditionals into inverted-conditional + long `BR` sequences.
- `rl78_abs_sym` is a linker-script workaround for immediate-value relocation composition.
