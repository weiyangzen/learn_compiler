# Research: sources/binutils-gdb/gas/config/tc-vax.c

Source group: `group-000204-6d6f7e0ee954`
Grouped report: `Docs/researches/groups/group-000204-6d6f7e0ee954_research.md`

## `sources/binutils-gdb/gas/config/tc-vax.c`
- Purpose: full GAS backend for VAX, including DEC/BSD-style operand parsing, synthetic jump opcodes, relaxation, fixup/reloc emission, floating literal handling, and optional ELF PIC support.
- Important symbols/configuration: `md_relax_table` encodes VAX branch/address relaxation states; `flag_want_pic` and other `flag_*` globals track legacy command-line switches; `exp_of_operand[]`, `seg_of_operand[]`, `v`, `big_operand_bits[][]`, and `float_operand[]` hold parsed operand state during assembly.
- Parser architecture: `vip_begin` builds the opcode hash and configures operand metacharacters; `vip_op` is the core operand parser for VAX addressing syntax; `vip` parses a full instruction into a `struct vit`. Synthetic instructions like `jbr`, `jneq`, `jacb*`, `jbs*`, `jaoblss` are defined in `synthetic_votstrs`.
- Assembly/relaxation flow: `md_assemble` runs `vip`, parses operand expressions with GAS expression machinery, chooses literal/immediate encodings, emits bytes or machine-dependent frags, and relies on `md_estimate_size_before_relax` plus `md_convert_frag` to widen branches and PC-relative addresses.
- Relocations: `md_apply_fix` writes resolved values or zero-initializes RELA fields for unresolved ones. `tc_gen_reloc` maps fixup size and PC-relative status to VAX reloc codes, with ELF PIC special cases for GOT/PLT-related relocations. `vax_cons` and `vax_cons_fix_new` support `%pcrel*()` relocation syntax in data directives.
- Dependencies visible here: `vax-inst.h` defines the parsed instruction/operand structures and VAX opcode constants; `opcode/vax.h` supplies the real opcode table; ELF support adds `elf/vax.h` plus `_GLOBAL_OFFSET_TABLE_`/`_PROCEDURE_LINKAGE_TABLE_` handling.
- Integration role: this file is both the target parser and encoder. It also provides jump-size helpers (`md_create_short_jump`, `md_create_long_jump`) and target float parsing via `md_atof`.
- Risks: this is old, hand-written parser code with many implicit conventions, global mutable state, and numerous fatal error paths. Relaxation state encodings are compact but opaque. Synthetic-instruction behavior depends on exact opcode flag bits (`VIT_OPCODE_SYNTHETIC`, `VIT_OPCODE_SPECIAL`) and on specific operand-width characters.
- Study notes: read `vip_op` first if you need VAX operand syntax; read `vip` next for mnemonic decoding; then trace `md_assemble` and the relax pipeline. For PIC behavior, focus on `md_estimate_size_before_relax` and `tc_gen_reloc`.
