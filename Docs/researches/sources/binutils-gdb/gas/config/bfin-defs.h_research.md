# Research: sources/binutils-gdb/gas/config/bfin-defs.h

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/bfin-defs.h`
Purpose: central Blackfin assembler type/config header defining register encoding taxonomy, expression trees, instruction list structures, and parser-facing utilities.

Important symbols/configuration:
- Register-group encoding scheme: `T_REG_*`, `T_NOGROUP`, `F_REG_HIGH/LOW`, `machine_registers`.
- Classification macros such as `IS_DREG`, `IS_PREG`, `IS_SYSREG`, `IS_DAGREG`, `REG_EQUAL`.
- Immediate/form taxonomy in `const_forms_t`.
- IR/data structures:
  - `struct bfin_insn` for encoded instruction fragments plus relocation metadata.
  - `Expr_Node` tree with node/operator enums for relocatable and computed expressions.
  - `Register`, `Macfunc`, `Opt_mode`.
- Emission/relocation APIs: `gencode`, `conscode`, `conctcode`, `note_reloc*`, `Expr_Node_Gen_Reloc`.
- Parser diagnostics/state: `parse_state`, `semantic_error*`, `set_start_state`, `insn_regmask`.

Dependencies:
- Includes `opcode/bfin.h` for opcode-layer definitions.
- Uses GAS core types like `symbolS`.

Integration role:
- This is the schema for the entire Blackfin frontend: lexer/parser, semantic checks, relocation generation, and encoder all share these enums and structs.

Risks:
- Many semantics are encoded as raw numeric constants and bit patterns; changes must preserve consistency across lexer/parser/encoder.
- Register grouping and pseudo-register distinctions are macro-heavy and can hide subtle bugs in comparisons.
- Header guard name `BFIN_PARSE_H` does not match filename, so cross-file inclusion assumptions should be checked carefully.

Study notes:
- `regno` packs both class and code; many helpers depend on that packed representation.
- `Expr_Node_Reloc` vs `Expr_Node_GOT_Reloc` indicates relocation flavor is represented in the parse tree, not only in fixups.
