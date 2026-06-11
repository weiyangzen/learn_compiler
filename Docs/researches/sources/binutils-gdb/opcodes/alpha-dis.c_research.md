# Research: sources/binutils-gdb/opcodes/alpha-dis.c

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/alpha-dis.c`
- Purpose: Alpha AXP disassembler entry point for libopcodes via `print_insn_alpha`.
- Important symbols: `osf_regnames` and `vms_regnames` select ABI-specific register names; `print_insn_alpha` lazily builds `opcode_index[AXP_NOPS+1]` to bucket `alpha_opcodes` by major opcode, computes `isa_mask` from `info->mach`, reads a 32-bit little-endian instruction with `bfd_getl32`, validates operand extractors, then prints mnemonic and operands.
- Dependencies: `disassemble_info` callbacks (`read_memory_func`, `memory_error_func`, `fprintf_func`, `print_address_func`), and Alpha tables/types from `opcode/alpha.h` (`alpha_opcodes`, `alpha_num_opcodes`, `alpha_operands`, `AXP_*` flags/macros).
- Integration role: runtime consumer of the static opcode/operand metadata defined in `alpha-opc.c`. It is the formatting layer that turns table matches into textual disassembly.
- Risks: the static `opcode_index` lazy init is unsynchronized and assumes single-writer safety. Matching is “first valid opcode wins”, so table order in `alpha_opc.c` is semantically critical. Signed extraction uses `1 << operand->bits`; that assumes operand widths remain within safe `int` range. Unknown instructions degrade to `.long %#08x`.
- Study notes: the two-pass operand handling matters: first pass uses extractor validation for fake/constraint operands, second pass formats only real operands. ABI flavor selection is only register naming; ISA selection is driven by `info->mach`.
