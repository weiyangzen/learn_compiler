# Research: sources/binutils-gdb/gas/config/tc-s12z.c

Source group: `group-000196-0cf0767d0c6d`
Grouped report: `Docs/researches/groups/group-000196-0cf0767d0c6d_research.md`

## `sources/binutils-gdb/gas/config/tc-s12z.c`
Purpose: GAS backend for Freescale/NXP S12Z, including a hand-written instruction parser/encoder, operand lexer, limited relocation handling, and mostly stubbed relaxation support.

Important symbols/configuration:
- Command-line state: `register_prefix`, `literal_prefix_dollar_hex`, `md_parse_option`, `s12z_init_after_args`.
- Parsing helpers:
  - `s12z_strtol` adds `$`-hex support.
  - Lexers: `lex_constant`, `lex_expression`, `lex_imm`, `lex_reg_name`, `lex_opr`, `lex_offset`, `lex_15_bit_offset`.
- Emission helpers:
  - `s12z_new_insn`, `emit_reloc`, `emit_opr`, `emit_ext24`, `emit_15_bit_offset`.
- Instruction model:
  - `struct instruction { name, page, opc, parse_operands, alt_opc }`
  - Large static `opcodes[]` table dispatches mnemonics to operand parsers.
- Operand parser families cover register/inherent, OPR modes, relative branches, shifts, bit manipulation, field extract/insert, multiply/divide/modulo/MAC variants, and page-2 opcodes.
- Relocation side:
  - `emit_reloc` uses `BFD_RELOC_S12Z_OPR` or plain width relocs.
  - `md_apply_fix` supports `BFD_RELOC_{8,16,24,32}`, `BFD_RELOC_S12Z_OPR`, and `BFD_RELOC_16_PCREL`.

Dependencies:
- GAS core plus `opcode/s12z.h` for register metadata (`registers`, `S12Z_N_REGISTERS`, register enums/bitmasks, `PAGE2_PREBYTE`).
- BFD big-endian put helpers (`bfd_putb16/24/32`).

Integration role:
- Unlike parser-generated RL78/RX backends, this file does nearly all syntax handling manually in C.
- Converts mnemonics and operand forms directly into instruction bytes and attaches relocs for unresolved symbolic operands.
- Exposes target identity (`s12z_arch_format`, `s12z_arch`, `s12z_mach`) and minimal ELF finalization hook.

Risks:
- Relaxation support is largely unimplemented: `md_relax_table` empty, `s12z_relax_frag`, `md_convert_frag`, and `md_estimate_size_before_relax` are stubs. Code that comments about deferred relax decisions effectively relies on limited existing machinery.
- The parser is order-dependent: duplicate mnemonics in `opcodes[]` are tried sequentially until one parser matches. Ambiguity and error locality depend on that order.
- `name[20]` in `md_assemble` assumes opcode mnemonics fit; protected by `gas_assert`, but still a fixed limit.
- `emit_reloc` forcibly zeroes `fx_addnumber` for some third-party tool compatibility; that is ABI-relevant and non-obvious.
- Error handling uses shared global `fail_line_pointer`; parser backtracking must be correct to avoid misleading diagnostics.

Study notes:
- `lex_opr` is the most important function: it defines S12Z addressing-mode encodings and when symbolic expressions become `BFD_RELOC_S12Z_OPR`.
- Several comments mention “defer to relax,” but the visible relaxation implementation is incomplete; treat those paths carefully when studying actual assembler capabilities.
- Page-2 instruction handling uses `PAGE2_PREBYTE` plus sometimes “kludge” negative `opc` placeholders for aliases.
