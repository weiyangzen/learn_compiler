# Research: sources/binutils-gdb/gas/config/tc-cr16.c

Source group: `group-000178-9e3acfebfd79`
Grouped report: `Docs/researches/groups/group-000178-9e3acfebfd79_research.md`

## `sources/binutils-gdb/gas/config/tc-cr16.c`
Purpose: CR16 GAS backend implementation for parsing mnemonics/operands, selecting opcode templates from `opcode/cr16.h`, encoding instructions, creating fixups/relocations, and handling assembler/linker relaxation for variable-length branches.

Important symbols/configuration:
- Global target hooks and syntax tables: `comment_chars`, `line_separator_chars`, `md_pseudo_table`, `md_relax_table`.
- Core state: `cr16_inst_hash`, register hash tables, global `instruction`, `output_opcode`, `relocatable`, `ins_parse`, `cur_arg_num`.
- Pseudo-op support: `l_cons` adds CR16-specific `.long`/`.4byte` handling, including unusual `@c` code-label tagging affecting `BFD_RELOC_CR16_NUM32a`.
- Relocation/fixup path: `cr16_cons_fix_new`, `tc_gen_reloc`, `md_apply_fix`, `cr16_force_relocation`, `md_pcrel_from`.
- Relaxation path: `md_estimate_size_before_relax`, `md_convert_frag`, `md_relax_table`.
- Parsing/assembly pipeline: `md_assemble` -> `cr16_assemble` -> `parse_insn`/`parse_operands` -> `assemble_insn` -> `print_insn`.

Dependencies:
- GAS core APIs from `as.h`, frag/fixup helpers, expression parser, DWARF hooks.
- Opcode/register/operand metadata from `opcode/cr16.h`.
- ELF relocation numbers from `elf/cr16.h`.
- BFD relocation lookup and object emission.

Integration role:
- Implements the full CR16 target-specific `md_*` hook set used by GAS.
- Converts symbolic operands into CR16 relocation types such as `BFD_RELOC_CR16_DISP*`, `IMM*`, `ABS*`, `REGREL*`, GOT/GOTC variants.
- Uses relaxation for branch growth from 8 -> 16 -> 24-bit displacements while keeping linker-visible fixups.

Risks:
- Heavy reliance on global mutable state (`instruction`, `cur_arg_num`, `output_opcode`, `code_label`) makes control flow fragile.
- Operand parsing mutates strings in place and walks delimiters manually; malformed input paths are easy bug sources.
- `get_index_register_pair` uses `||` in a predicate that looks suspiciously always-true for most values, so index-pair validation deserves scrutiny.
- `parse_operands` has an unused `allocated` path except for register-list style code not present here.
- `md_apply_fix` writes resolved values then resets `fx_done` to 0 for debug/linkrelax behavior; this is non-obvious and easy to misread.
- Several instruction-specific rewrites (`bal`, `lsh*` -> `ashu*`, `adjust_if_needed`) encode policy in ad hoc branches.

Study notes:
- Read this together with `opcode/cr16.h` to understand `operand_type`, `argtype`, `instruction->flags`, and opcode table ordering assumptions.
- The key design is table-driven matching plus late relocation selection in `process_label_constant`.
- `print_constant`/`print_operand` contain the ABI-relevant bit layout rules.
