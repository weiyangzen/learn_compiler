# Research: sources/binutils-gdb/include/opcode/metag.h

Source group: `group-000486-75cc03bfe142`
Grouped report: `Docs/researches/groups/group-000486-75cc03bfe142_research.md`

## `sources/binutils-gdb/include/opcode/metag.h`

- Purpose: complete Meta/Meta2 opcode description header, including register-name tables, condition-code naming, instruction encoding categories, and the actual static opcode template table `metag_optab[]`.
- Important symbols:
  - Register metadata: `enum metag_unit`, `metag_reg`, and static tables `metag_regtab`, `metag_dsp_regtab`, `metag_dsp_tmpl_regtab`, `metag_acftab`.
  - Instruction taxonomy: `enum insn_encoding`, `enum insn_type`, `insn_template`.
  - Condition systems: `enum cond_code`, `enum scond_code`, `enum fcond_code`, and split-condition tables for GP/DSP/FPU forms.
  - Table-construction macros: `COND_INSN`, `FCOND_INSN`, `TEMPLATE_INSN`.
  - Bitfield helpers and masks such as `MAJOR_OPCODE`, `MINOR_OPCODE`, `IMM*` masks, `UNIT_MASK`, `DSP_REG_MASK`, etc.
- Dependencies and configuration:
  - Pure header data except for trailing function declarations (`metag_get_set_size_bytes`, etc.).
  - Uses `ATTRIBUTE_UNUSED` for one table, so includers rely on compiler support/macros supplied elsewhere in binutils headers.
  - Core feature flags (`CoreMeta11`, `CoreMeta12`, `CoreMeta21`, `FpuMeta21`, `DspMeta21`) gate entries inside a single consolidated optab.
- Integration role:
  - `metag_optab[]` is the main assembler/disassembler database: mnemonic, core flags, opcode/mask, instruction domain, encoding family, and argument-shape flags.
  - The register tables are not just names; several comments note they are ordered for longest-match parsing or encoding suitability, especially for DSP template registers.
  - Macros like `COND_INSN` expand one semantic instruction into many suffixed aliases (`EQ`, `NE`, `FEQ`, `UNE`, etc.), keeping the table dense but mechanically generated.
- Risks:
  - The file explicitly warns that `metag_optab[]` ordering is critical. Reordering entries can change decode preference or alias resolution.
  - Large static tables live in the header, so every translation unit including it gets a private copy; acceptable for generated metadata, but costly and easy to misuse.
  - Condition-expansion macros generate many near-duplicate entries; small macro mistakes can introduce broad mnemonic/encoding mismatches.
  - DSP template register tables depend on subtle load/store indexing and longest-string matching; manual edits are especially fragile.
- Study notes: this is more than a declaration header; it is a substantial portion of the target description itself. For understanding behavior, start with `insn_template`, then the condition-expansion macros, then inspect how `metag_optab[]` groups GP, FPU, DSP, and DSP-FPU instructions.
