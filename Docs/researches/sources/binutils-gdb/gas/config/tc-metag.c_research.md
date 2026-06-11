# Research: sources/binutils-gdb/gas/config/tc-metag.c

Source group: `group-000188-d78ae39e4a77`
Grouped report: `Docs/researches/groups/group-000188-d78ae39e4a77_research.md`

## `sources/binutils-gdb/gas/config/tc-metag.c`

- Purpose: GAS backend for Imagination Meta. It implements a mostly hand-written parser/encoder for GP, FPU, DSP, and DSP+FPU instructions, plus relocation parsing/application, alignment padding, and command-line CPU/FPU/DSP selection.
- Important symbols and parser structure:
  - `metag_insn` is the central parsed-insn record: instruction class, split condition, final bits/length, FPU/DSP modifiers, and at most one relocation.
  - `metag_addr` models address operands, including base/offset regs, increment modes, immediate expressions, and per-address reloc types.
  - Parser dispatch is table-driven: mnemonic lookup (`mnemonic_htab`) returns one or more `insn_template` entries, then `insn_parsers[encoding]` selects a specialized encoder routine.
  - Prefix decoding in `parse_prefix` is substantial: `F...` adds width/action flags and split conditions for FPU; `D...` adds DSP width/action/modifier flags and optional DSP-FPU mixed mode.
- Dependencies:
  - Uses GAS core expression/fixup APIs (`expression`, `fix_new_exp`, `frag_more`, `dwarf2_emit_insn`).
  - Uses Meta opcode/register/template tables from `opcode/metag.h`.
  - Uses `hashtab.h` for mnemonic/register/condition lookup tables built lazily on first assembly.
- Integration role:
  - `md_parse_option` interprets `-mcpu=`, `-mfpu=`, and `-mdsp=` by prefix-matching against option tables; `md_show_usage` exposes these.
  - `md_begin` initializes character classification tables; actual opcode/register hash tables are built lazily in `md_assemble`.
  - `md_assemble` parses prefixes, validates requested optional units (`mfpu_opt`, `mdsp_opt`), parses one instruction, and emits bytes plus reloc if needed.
  - `metag_parse_name` teaches GAS symbol parsing about `@GOTOFF`, `@GOT`, `@PLT`, and TLS suffixes by encoding them as `O_PIC_reloc`/`X_md`.
  - Relocation flow is split across parse-time tagging (`parse_imm*`, `parse_imm_addr`), `tc_gen_reloc`, `metag_force_relocation`, `metag_fix_adjustable`, and `md_apply_fix`.
- Notable behavior:
  - Parsing is very syntax-driven and largely validates encoding legality inline: unit pairing, short-unit requirements, immediate ranges, accumulator legality, quickrot constraints, DSP template forms, and memory-update restrictions.
  - Many helpers support multiple operand grammars for the same mnemonic, especially in DSP and FPU/DSP space (`parse_dalu` is the most complex).
  - Alignment handling is custom: `metag_handle_align` fills odd bytes with zero then emits repeated 4-byte noops for code alignment.
  - No assembler relaxation is implemented; `md_estimate_size_before_relax` and `md_convert_frag` abort if called.
- Risks:
  - The backend is large and mostly manual bitfield packing. Bugs are likely to be encoding-specific and hard to isolate, especially in DSP/FPU mixed instructions and template definitions.
  - Many parse helpers mutate `input_line_pointer` or temporarily edit strings around GAS expression parsing (`parse_addr_offset` around `"++"`), which is fragile.
  - Hash tables assume collision-free insertion in some tables via `gas_assert`; this relies on the static opcode/register tables being internally consistent.
  - Some command-line option matching is prefix-based (`strncmp` with provided length), so abbreviated CPU/FPU/DSP names are accepted; that can be convenient but ambiguous if tables grow.
- Study notes:
  - Best reading path: `md_assemble` -> `parse_prefix` -> `parse_insn` -> the relevant `parse_*` encoder for a family.
  - For ABI/reloc work, focus on `parse_imm8/16/19`, `parse_imm_addr`, `metag_parse_name`, `output_insn`, `tc_gen_reloc`, and `md_apply_fix`.
  - For DSP work, `parse_dalu` and template helpers are the center of gravity.
