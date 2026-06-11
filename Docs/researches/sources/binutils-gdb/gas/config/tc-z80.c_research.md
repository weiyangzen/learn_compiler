# Research: sources/binutils-gdb/gas/config/tc-z80.c

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/tc-z80.c`
This is the full Z80-family assembler backend: option parsing, CPU/extension policy (`ins_ok`, `ins_err`, `cpu_mode`, `sdcc_compat`), register and condition parsing, instruction selection/encoding (`instab` plus many `emit_*` helpers), pseudo-ops, reloc/fixup emission, custom float encoders, and DWARF hooks. It depends on GAS core parsing APIs, `elf/z80.h` relocations, BFD machine ids, and DWARF helpers; integration is through `md_begin`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, and the pseudo-op table. Main risks are the large amount of mutable global parse state, direct line rewriting in `z80_start_line_hook`, duplicated range enforcement across emit/apply stages, and a visibly suspicious `get_str_to_float` decision chain whose `strcasecmp(...) != 0` tests appear inverted for `half`/`single`/`double`; study it by following `parse_exp*` -> `emit_*` -> relocation application.
