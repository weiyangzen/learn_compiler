# Research: sources/binutils-gdb/opcodes/fr30-desc.c

Source group: `group-000543-6e147c4b7c47`
Grouped report: `Docs/researches/groups/group-000543-6e147c4b7c47_research.md`

## `sources/binutils-gdb/opcodes/fr30-desc.c`
- Purpose: machine-generated FR30 CPU descriptor data and lifecycle code. It defines attributes, ISA/mach tables, keyword tables, hardware/ifield/operand/instruction metadata, and CPU open/close routines.
- Important symbols: `fr30_cgen_*_attr_table` families define metadata domains; `fr30_cgen_isa_table` / `fr30_cgen_mach_table` describe variant geometry; keyword tables such as `fr30_cgen_opval_gr_names` and `fr30_cgen_opval_cr_names` define textual register names; `fr30_cgen_ifld_table` describes instruction bitfields; `FR30_F_I20_MULTI_IFIELD` shows a virtual operand split across multiple concrete fields; `fr30_cgen_operand_table` and `fr30_cgen_insn_table` define the semantic model; `fr30_cgen_cpu_open`, `fr30_cgen_rebuild_tables`, and `fr30_cgen_cpu_close` manage descriptor construction and teardown.
- Configuration notes: endianness is mandatory at CPU-open time; base mach is always forced on; operand attributes include flags like `HASH_PREFIX`, `PCREL_ADDR`, `SIGN_OPT`, `SEM_ONLY`, and `VIRTUAL`; some instructions are marked `NOT_IN_DELAY_SLOT`, `COND_CTI`, `UNCOND_CTI`, `DELAY_SLOT`, `RELAXABLE`, or `RELAXED`.
- Dependencies: core CGEN table structures, bitset helpers, `xmalloc`, regex cleanup for instruction regexes built elsewhere, and FR30 opcode/header definitions.
- Integration role: this is the root descriptor provider. Other FR30 generated modules assume its tables and the `CGEN_CPU_DESC` it builds are already initialized.
- Risks: dynamic memory is spread across multiple tables and regex objects, so correct close-time cleanup matters; `build_insn_table` intentionally keeps all instructions rather than pruning unsupported ones, trading memory for better diagnostics; operand and hardware selection create sparse enum-indexed tables with holes, so callers must use the generated enums consistently.
- Study notes: use this file to understand the FR30 model hierarchy: hardware names -> instruction fields -> operands -> base instruction identities. The operand table is especially useful because it shows which textual operands are direct fields, virtual composites, PC-relative addresses, or semantic-only placeholders.
