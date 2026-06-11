# Research: sources/binutils-gdb/opcodes/or1k-desc.c

Source group: `group-000572-0969cc15ac74`
Grouped report: `Docs/researches/groups/group-000572-0969cc15ac74_research.md`

## `sources/binutils-gdb/opcodes/or1k-desc.c`
- Machine-generated CGEN descriptor implementation for OpenRISC/or1k. It materializes the architecture database used by libopcodes/GDB: attribute tables, ISA/mach variants, register keywords, hardware/ifield/operand/instruction tables, and CPU descriptor lifecycle.
- Important symbols:
  - `or1k_cgen_ifield_attr_table`, `or1k_cgen_hardware_attr_table`, `or1k_cgen_operand_attr_table`, `or1k_cgen_insn_attr_table` define boolean/non-boolean metadata such as `PCREL-ADDR`, `ABS-ADDR`, `VIRTUAL`, `DELAY-SLOT`, `FORCED-CTI`.
  - `or1k_cgen_isa_table` and `or1k_cgen_mach_table` declare one ISA (`openrisc`) and two machine variants (`or32`, `or32nd`).
  - `or1k_cgen_opval_h_gpr` and `or1k_cgen_opval_h_fsr` map textual register names to numeric values, including aliases `lr`, `sp`, `fp`.
  - `or1k_cgen_hw_table`, `or1k_cgen_ifld_table`, `or1k_cgen_operand_table`, `or1k_cgen_insn_table` are the core decode/encode metadata.
  - `or1k_cgen_cpu_open`, `or1k_cgen_cpu_open_1`, `or1k_cgen_cpu_close`, and `or1k_cgen_rebuild_tables` construct and own the per-target `CGEN_CPU_TABLE`.
- Dependencies visible here are CGEN core types/macros from `or1k-desc.h` and `opcode/cgen.h` transitively, opcode semantics from `or1k-opc.h`, BFD/libopcodes glue, `xregex.h` for regex cleanup in close, and `libiberty` allocation helpers like `xmalloc`.
- Integration role:
  - This is the central registry consumed by the disassembler (`or1k-dis.c`) and instruction builder/extractor (`or1k-ibld.c`).
  - `build_hw_table`, `build_operand_table`, and `build_insn_table` select table entries per mach/ISA and populate `cd`.
  - `or1k_cgen_cpu_open` requires explicit endianness and optionally BFD mach name; it sets `rebuild_tables`, insn sizing, and overflow policy.
- Risks:
  - The file is generated; manual edits will be lost and bugs likely originate in the CGEN spec/generator.
  - `build_insn_table` intentionally includes all instructions even if mach filtering might exclude related operands/hardware, a mismatch the comment explicitly calls out.
  - The tables are enormous, especially the SPR/GPR hardware entries; debugging wrong enum indexes or attribute bits is tedious.
  - `or1k_cgen_cpu_open` aborts on missing endianness or unsupported open args, so callers must provide valid setup.
- Study notes:
  - Follow the data flow from `or1k_cgen_cpu_open` to `or1k_cgen_rebuild_tables`, then into the disassembler/builder init functions.
  - The multi-ifield definitions (`OR1K_F_*_MULTI_IFIELD`) are the key to split immediates and register-pair encodings.
  - Control-transfer behavior is encoded as instruction attributes, not ad hoc logic in the disassembler.
