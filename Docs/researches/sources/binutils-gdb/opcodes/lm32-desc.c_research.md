# Research: sources/binutils-gdb/opcodes/lm32-desc.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-desc.c`
- Purpose: CGEN-generated LM32 CPU description implementation. It defines machine/ISA metadata, attribute tables, register/CSR keywords, operand/field tables, and CPU descriptor construction/teardown.
- Important symbols/config: `lm32_cgen_opval_h_gr` and `lm32_cgen_opval_h_csr` hold register/CSR keyword maps; `lm32_cgen_ifld_table`, `lm32_cgen_operand_table`, and `lm32_cgen_insn_table` define the architectural schema; `lm32_cgen_cpu_open` and `lm32_cgen_cpu_close` allocate and free a `CGEN_CPU_TABLE`.
- Dependencies: uses CGEN core types (`CGEN_CPU_TABLE`, bitsets, tables), BFD machine naming via `bfd_lookup_arch` callers, regex cleanup for instruction regexes compiled elsewhere, and `xmalloc`/`free`.
- Integration role: central descriptor factory for both assembler and disassembler paths. Rebuild helpers select hardware/operand subsets by mach/ISA and expose instruction sizing/endian metadata consumed by decoding/encoding code.
- Risks/study notes: LM32 only exposes one ISA/mach here, but the code is generic and supports multiple selections. `lm32_cgen_cpu_open` aborts if endianness is unspecified. Cleanup frees compiled regex storage for both macro and normal instruction tables; any future change adding extra allocations must be mirrored here.
