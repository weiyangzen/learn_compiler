# Research: sources/binutils-gdb/opcodes/disassemble.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/disassemble.c`
- Purpose: Central architecture dispatch and target-specific initialization/freeing for libopcodes disassemblers, plus option-string utilities and assertion/error helpers.
- Important symbols: `disassembler()` maps `bfd_architecture` to `print_insn_*` or target factory functions; `disassembler_usage()` prints per-target option help; `disassemble_init_for_target()` mutates `disassemble_info` for targets needing relocations, styled output, skip-zero behavior, or private state; `disassemble_free_target()` frees target-private allocations; `remove_whitespace_and_extra_commas()` and `for_each_disassembler_option()` process option strings; `opcodes_assert()` and `disassemble_set_printf()` are utility helpers.
- Dependencies: Includes internal `disassemble.h`, `safe-ctype.h`, and `opintl.h`; depends on many target-specific printers/init/free helpers conditionally compiled by `ARCH_*` macros.
- Integration role: This is the top-level routing layer between BFD architecture selection and concrete disassembler implementations.
- Risks: Large compile-time switch table must stay synchronized with `ARCH_all` defines and available target objects. Some branches mutate `info->private_data`; cleanup symmetry matters.
- Study notes: D10V and D30V are simple cases here: `bfd_arch_d10v -> print_insn_d10v`, `bfd_arch_d30v -> print_insn_d30v`, with no extra per-target init/free logic shown.
