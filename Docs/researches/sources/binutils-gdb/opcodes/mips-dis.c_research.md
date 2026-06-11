# Research: sources/binutils-gdb/opcodes/mips-dis.c

Source group: `group-000566-32f01e447954`
Grouped report: `Docs/researches/groups/group-000566-32f01e447954_research.md`

## `sources/binutils-gdb/opcodes/mips-dis.c`

Purpose: this is the main MIPS disassembler implementation used by GDB/objdump-style consumers. It selects ISA mode, parses user options, chooses naming conventions, decodes standard MIPS, MIPS16, and microMIPS instructions, prints operands, and reports instruction metadata such as branch type and memory-reference size.

Important symbols/configuration:
- Large static name tables define printable register names for GPR/FPR/CP0/CP1/HWR/MSA control registers across ABIs and architectures.
- `mips_abi_choices[]` and `mips_arch_choices[]` are the main configuration registries. They map option strings and BFD machine numbers to ISA, processor, ASE flags, and register naming tables.
- Global mutable state (`mips_processor`, `mips_isa`, `mips_ase`, `micromips_ase`, `mips_*_names`, `no_aliases`) is reset by `set_default_mips_dis_options` and then modified by `parse_mips_dis_options`.
- `mips_convert_abiflags_ases` and `mips_calculate_combination_ases` translate ELF ABI flags into internal opcode ASE flags, including derived combinations like `ASE_XPA_VIRT`.
- `print_reg`, `print_insn_arg`, `print_insn_args`, and `validate_insn_args` are the generic operand-printing/validation core shared across MIPS and microMIPS.
- `print_insn_mips`, `print_insn_mips16`, and `print_insn_micromips` are the three format-specific decoders.
- `_print_insn_mips`, `print_insn_big_mips`, and `print_insn_little_mips` are the public dispatch entry points.
- `disassembler_options_mips` and `print_mips_disassembler_options` expose supported `-M` options.

Dependencies:
- `opcode/mips.h` provides opcode tables, operand types, and helper functions like `mips_extract_operand`, `mips_decode_int_operand`, `mips_decode_reg_operand`, `opcode_is_member`, `decode_mips_operand`, `decode_mips16_operand`, and the external opcode arrays.
- `elf-bfd.h`, `elf/mips.h`, `elfxx-mips.h` are used to inspect ELF headers and `.MIPS.abiflags`.
- `disassemble.h` provides `disassemble_info` and printing hooks.
- This file directly integrates with `micromips-opc.c` via `micromips_opcodes`, `bfd_micromips_num_opcodes`, and `decode_micromips_operand`.

Integration role:
- It is the glue between binary/container metadata and the opcode tables. It converts ELF/BFD attributes and command-line-style options into the exact decoding rules used for rendering instructions.
- It also feeds semantic hints back through `disassemble_info` (`insn_type`, `branch_delay_insns`, `target`, `data_size`) so downstream tools can reason about control flow and memory ops.

Risks:
- The disassembler uses global mutable configuration, so it is not obviously reentrant or thread-safe.
- `print_insn_mips` builds a static opcode hash once, but hash construction depends on `no_aliases`; later calls with different alias settings may not get an ideally rebuilt index.
- Compressed-mode detection is heuristic-heavy: odd addresses, symbol flags, ELF `st_other`, and `EF_MIPS_ARCH_ASE_MICROMIPS` all influence dispatch.
- CP0 name rendering and special operand handling are tightly coupled to opcode spelling conventions like “instruction name ends in `0`/`1`”.
- The code mixes raw bit tests, operand DSL decoding, and architecture tables; regressions can appear as incorrect pretty-printing rather than hard failures.

Study notes:
- Start with `_print_insn_mips` to understand mode dispatch.
- Then read `set_default_mips_dis_options` plus `parse_mips_dis_options` to see how ISA/ASE/register naming are chosen.
- For output generation, the most important path is `print_insn_*` -> `validate_insn_args` -> `print_insn_args` -> `print_insn_arg`.
- The MIPS16 path is substantially different because of `EXTEND`, 16/32-bit mixed encodings, and save/restore special cases.
