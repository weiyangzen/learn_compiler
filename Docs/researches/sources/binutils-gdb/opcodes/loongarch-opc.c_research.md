# Research: sources/binutils-gdb/opcodes/loongarch-opc.c

Source group: `group-000556-e5fe36aaa2b9`
Grouped report: `Docs/researches/groups/group-000556-e5fe36aaa2b9_research.md`

## `sources/binutils-gdb/opcodes/loongarch-opc.c`
Purpose: central opcode/pseudo-opcode catalog for LoongArch in GNU opcodes. It defines register naming tables, macro-expansion templates for assembler pseudos, and the `loongarch_ASEs` registry that groups opcode tables by ISA/extension availability.

Important symbols/configuration:
- `LARCH_opts`: global feature/config state; visible defaults are `.relax = 1` and `.thin_add_sub = 0`. Its nested `ase_*` fields are used everywhere as include/exclude gates.
- `loongarch_insn_length()`: hardcodes 4-byte instruction size for all decoded instructions.
- Register-name tables: `loongarch_r_*`, `loongarch_f_*`, `loongarch_v_normal_name`, `loongarch_x_normal_name`, plus CFI-name variants and deprecated aliases. These are ABI-facing disassembly/assembly string maps.
- Large macro string families such as `INSN_LA_ABS*`, `INSN_LA_PCREL*`, `INSN_LA_GOT*`, `INSN_LA_TLS_*`, `INSN_LA_CALL*`, `INSN_LA_TLS_DESC*`: pseudo-instruction expansions tied to relocation syntax and ABI mode.
- Opcode tables:
  - `loongarch_macro_opcodes`: assembler macros/pseudos (`la.*`, TLS helpers, `call`, `tail`, `ud`).
  - `loongarch_alias_opcodes`: disassembly aliases like `move`, `nop`, `ret`, `jr`, `bltz`.
  - `loongarch_fix_opcodes`, `*_float_opcodes`, `*_load_store_opcodes`, `loongarch_jmp_opcodes`, `loongarch_lsx_opcodes`, `loongarch_lasx_opcodes`, `loongarch_lvz_opcodes`, `loongarch_lbt_opcodes`: raw encoding tables for ISA subsets.
- `loongarch_ASEs[]`: top-level registration table pairing an ASE gate with an opcode array.

Dependencies:
- `opcode/loongarch.h` provides `struct loongarch_opcode`, `struct loongarch_ase`, `insn_t`, operand-format conventions, and ASE members inside `LARCH_opts`.
- `libiberty.h` supplies portability helpers/macros such as `ATTRIBUTE_UNUSED`.

Integration role:
- This file is the data backbone for LoongArch assembler/disassembler behavior in binutils/gdb opcodes.
- Macro entries encode ABI and relocation policy directly, so assembler pseudo lowering and disassembler alias selection both depend on table ordering and ASE gating.
- The visible LSX/LASX/LVZ/LBT tables extend the base ISA with vector, virtualization, and binary-translation instructions.

Risks:
- Table order is semantically significant; alias/specific forms must precede more general matches.
- Huge manually maintained literal tables are prone to mask/opcode drift and copy-paste mistakes.
- Include/exclude gates are easy to misconfigure because they are pointers into mutable global option state.
- Pseudo expansions embed relocation spellings in strings; ABI or relocation changes require synchronized updates here and in parsers/reloc handlers.

Study notes:
- Read this as declarative metadata, not algorithmic code.
- Start with `loongarch_macro_opcodes`, `loongarch_alias_opcodes`, and `loongarch_ASEs[]`; those explain how the rest of the tables are surfaced.
- The register-name arrays are the visible ABI naming contract for pretty-printing and parsing.
