# Research: sources/binutils-gdb/gas/config/tc-pdp11.c

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-pdp11.c`
Purpose: GAS backend for PDP-11. It implements manual instruction parsing, CPU/extension option handling, PDP-11-specific byte ordering, relocation generation, and a few target pseudo-ops.

Important symbols/configuration:
- `struct pdp11_code`: compact parsed operand/instruction representation, including optional extra word and one relocation record.
- `pdp11_extension[]`, `asm_option[]`, `set_option`, `set_cpu_model`, `set_machine_model`: instruction-set and CPU-family feature gating.
- Parser helpers: `parse_reg`, `parse_ac5`, `parse_expression`, `parse_op_no_deferred`, `parse_op_noreg`, `parse_op`, `parse_fop`.
- `md_assemble`: looks up opcode metadata from `opcode/pdp11.h`, parses operands according to opcode form, emits base word and optional extension words/fixups.
- `md_number_to_chars` / `md_chars_to_number`: implement PDP-11 mixed-endian word ordering, especially for 32-bit values.
- Pseudo-ops: `.bss` switches subsection; `.even` aligns to 2-byte boundary.

Dependencies:
- `opcode/pdp11.h` supplies opcode tables, aliases, operand form enums, extension IDs, and instruction metadata.
- GAS expression/fixup APIs and BFD reloc enums, including PDP-11-specific `BFD_RELOC_PDP11_DISP_6_PCREL`.
- External `flonum_gen2vax` for immediate float literal conversion; `vax_md_atof` for floating constants.

Integration role:
- `md_begin` builds opcode/alias hash tables.
- `md_parse_option` exposes extension toggles and model presets through `-m`, `--cpu`, `--machine`, and `--pic`.
- `tc_gen_reloc` converts internal fixups to object relocations and adjusts addends for section VMA handling.
- `md_apply_fix` patches encoded instruction/data fields using PDP-11 layout rules and pcrel packing rules.

Risks:
- Parsing is heavily hand-written and syntax-sensitive; many failure paths depend on exact whitespace and punctuation handling.
- `md_apply_fix` manually inserts relocated bits into preexisting instruction words; wrong `fx_r_type` or field width would silently corrupt encoding.
- Several opcode forms only accept symbol operands for branches/displacements; unsupported expression forms fail late.
- PIC is tracked as an assembler option but not visibly consumed in this file beyond configuration state.

Study notes:
- The operand parser mirrors PDP-11 addressing modes directly, so reading `parse_op_no_deferred` is the fastest way to understand emitted mode bits.
- The backend distinguishes general registers and floating AC registers explicitly, with shared parsing but different legality checks.
- Endianness is unusual: 16-bit words are little-endian, but 32-bit values are stored as word-swapped pairs.
