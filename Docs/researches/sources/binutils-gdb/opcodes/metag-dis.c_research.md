# Research: sources/binutils-gdb/opcodes/metag-dis.c

Source group: `group-000565-13b1c0951d5b`
Grouped report: `Docs/researches/groups/group-000565-13b1c0951d5b_research.md`

## `sources/binutils-gdb/opcodes/metag-dis.c`
- Purpose: table-driven disassembler for Meta instructions. It reads one 32-bit word, matches it against `metag_optab`, then formats operands/prefixes through an `encoding -> printer` dispatch table.
- Important symbols/configuration: `print_insn_metag`; size helpers `metag_get_set_size_bytes`, `metag_get_set_ext_size_bytes`, `metag_cond_set_size_bytes`; register lookup helpers (`lookup_reg_name`, `lookup_pair_reg_name`, `lookup_o2r`, `lookup_acf_name`); many `print_*` formatters for GP, FPU, DSP, cache, branch, and template-style instructions; `insn_printers[ENC_MAX]` is the central formatter map.
- Dependencies: heavily depends on `opcode/metag.h` for `metag_optab`, register/condition tables, masks, units, and template metadata; uses `disassemble_info` callbacks for memory reads, printing, and symbolic address rendering; uses `bfd_getl32` and `bfd_vma`.
- Integration role: this is the pretty-printer layer for Meta opcode metadata. Decode ownership is split: opcode classification lives in `metag_optab`, while this file reconstructs operand syntax, prefixes (`F`, `D...`, etc.), paired registers, post-increment forms, and PC-relative targets.
- Risks: opcode matching is a linear scan; no explicit unknown-instruction text is emitted when nothing matches, `print_insn_metag` still returns `4`; several buffer-building helpers assume truncation is harmless, but `lookup_reg_list` subtracts `snprintf`’s would-have-written length from `remaining`, which can underflow after truncation; some manual `strcpy`/`strcat` assembly in DSP/MMOV paths is size-sensitive.
- Study notes: the file is easiest to read by grouping printers by ISA subset: GP (`print_alu`, `print_shift`, `print_cmp`), memory (`print_get_set*`, `print_mget_mset`, `print_cache*`), FPU (`print_f*`), DSP (`print_d*`). The semantic decode mostly comes from bitfield extraction plus `template->meta_opcode/meta_mask/arg_type/encoding`.
