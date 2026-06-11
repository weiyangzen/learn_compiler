# Research: sources/binutils-gdb/gas/config/tc-xstormy16.c

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-xstormy16.c`

- Purpose: assembler backend for Sanyo XSTORMY16 built on CGEN. It initializes the CGEN CPU description, delegates instruction parsing/encoding to CGEN, and adds target-specific fixup/relocation behavior, especially `@fptr(...)`.
- Important symbols/config:
  - `xstormy16_insn` bundles CGEN instruction, fields, encoded buffer, fixups, and operand indices for one instruction.
  - `md_pseudo_table` overrides `.word` to `cons` with size `4`, which is target-visible behavior.
  - `O_fptr_symbol` extends the expression operator space for function-pointer syntax handling.
  - `skipping_fptr` is a parser-state flag used to suppress `@fptr` tagging in differences like `@fptr(foo) - @fptr(bar)`.
- Core assembly flow:
  - `md_begin` opens the CGEN CPU descriptor with little-endian mode, initializes assembler tables, and registers `gas_cgen_parse_operand`.
  - `md_assemble` resets parser state, initializes GAS CGEN parsing, asks `xstormy16_cgen_assemble_insn` to parse/encode, then finalizes with `gas_cgen_finish_insn`.
- `@fptr` handling:
  - `md_operand` recognizes `@fptr(expr)`, validates syntax, parses the nested expression, and converts symbolic expressions into `O_fptr_symbol` unless it detects subtraction of two fptr expressions.
  - `xstormy16_cons_fix_new` maps `O_fptr_symbol` to `BFD_RELOC_XSTORMY16_FPTR16` for 2-byte data fixups, but degrades 4-byte cases to plain `BFD_RELOC_32` for debug data.
  - `xstormy16_cgen_record_fixup_exp` does the same for instruction operands, restricting support to `XSTORMY16_OPERAND_IMM16` and shifting `fx_where` by 2.
- Relocations/fixups:
  - `md_pcrel_from_section` leaves cross-section/forced relocations for the linker, otherwise uses frag address plus fixup offset.
  - `md_cgen_lookup_reloc` maps CGEN operand kinds to BFD relocation codes and adjusts `fx_where` / `fx_addnumber` for packed or PC-relative fields.
  - `xstormy16_force_relocation` forces out `BFD_RELOC_XSTORMY16_FPTR16`; `xstormy16_fix_adjustable` keeps vtable and fptr relocs symbol-based.
  - `xstormy16_md_apply_fix` is a customized copy of generic CGEN fixup application:
    - upgrades generic relocations to PC-relative forms when needed,
    - resolves CGEN operand reloc placeholders (`fx_r_type >= BFD_RELOC_UNUSED`),
    - directly inserts resolved values into instruction fields,
    - zeroes unresolved in-place values because this is treated as a RELA port,
    - accumulates final addends in `fx_addnumber`.
- Dependencies/integration role:
  - Strongly depends on CGEN (`cgen.h`, `xstormy16-desc.h`, `xstormy16-opc.h`) for instruction definitions and operand insertion logic.
  - Uses GAS core fixup and data emission paths for both instruction and data relocations.
- Risks:
  - `xstormy16_md_apply_fix` is a fork of generic CGEN logic; divergence from upstream helper behavior is a maintenance risk.
  - `fx_where += 2` adjustments appear in multiple relocation paths; incorrect offset assumptions would corrupt packed instruction relocations.
  - No assembler relaxation is supported; both `md_estimate_size_before_relax` and `md_convert_frag` abort.
- Study notes:
  - This backend is mostly “CGEN plus target exceptions.” The exceptions are the important part: `@fptr`, packed-field relocation offsets, and RELA-style fixup handling.
  - The special handling for `@fptr(foo) - @fptr(bar)` is easy to miss but important for generated computed-goto style code.
