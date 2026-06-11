## `sources/binutils-gdb/opcodes/mep-desc.c`

Partial-view notes for the visible tail of the file.

**Purpose**
This chunk does two jobs:
1. It continues a large static `mep_cgen_insn_table`-style initializer for MeP coprocessor instructions.
2. It defines the runtime table-builder/open/close path used to materialize a `CGEN_CPU_DESC` from the generated metadata.

**Important symbols and configuration**
The visible instruction records are highly regular. Each entry binds:
- An enum id such as `MEP_INSN_CPACMPEQ_B_P0_P1`
- Internal and assembly names such as `"cpacmpeq_b_P0_P1"` and `"cpacmpeq.b"`
- A fixed width `32`
- Attribute payload describing machine mask, syntax class bytes, operand/result type, config, and scheduling slots

Patterns visible in the metadata:
- `A(VOLATILE)` marks stateful or accumulator-style operations; many `a1`/accumulate instructions carry it.
- `A(OPTIONAL_CP_INSN)` marks coprocessor instructions as optional ISA features.
- `CPTYPE_*` encodes operand/result lane shape or bus type, e.g. `CPTYPE_V8QI`, `CPTYPE_V4HI`, `CPTYPE_V2SI`, `CPTYPE_CP_DATA_BUS_INT`, `CPTYPE_VECT`.
- `CRET_*` describes result behavior, mainly `CRET_VOID` and `CRET_FIRST`.
- Slot masks such as `SLOTS_P0S`, `SLOTS_P0`, `SLOTS_P1` constrain which issue slots may carry the instruction.
- Immediate naming like `imm3p5`, `simm8p0`, `imm16p0` is encoded only in comments/operand choices visible here.

The helper functions below the table are the main non-generated logic:
- `lookup_mach_via_bfd_name`
- `build_hw_table`
- `build_ifield_table`
- `build_operand_table`
- `build_insn_table`
- `mep_cgen_rebuild_tables`
- `mep_cgen_cpu_open`
- `mep_cgen_cpu_open_1`
- `mep_cgen_cpu_close`

**Dependencies**
Visible dependencies are all on CGEN/binutils infrastructure:
- Static generated tables: `mep_cgen_hw_table`, `mep_cgen_ifld_table`, `mep_cgen_operand_table`, `mep_cgen_insn_table`, `mep_cgen_isa_table`, `mep_cgen_mach_table`
- CGEN types/macros: `CGEN_CPU_TABLE`, `CGEN_CPU_DESC`, `CGEN_HW_ENTRY`, `CGEN_OPERAND`, `CGEN_IBASE`, `CGEN_INSN`, `CGEN_BITSET`, `CGEN_MACH`, `CGEN_ISA`, `CGEN_*_ATTR_VALUE`
- Utility/runtime: `xmalloc`, `memset`, `strcmp`, `fprintf`, `fputc`, `abort`, `regfree`, `va_list`
- Internationalized error path via `_()` and `opcodes_error_handler`

**Integration role**
`mep_cgen_cpu_open` is the construction entrypoint for disassembly/assembly users of this backend. It parses varargs configuration, resolves machine selection, requires explicit endianness, copies ISA selection, then calls `mep_cgen_rebuild_tables`. Rebuild populates:
- hardware table filtered by selected machs
- instruction-field table
- operand table filtered by selected machs
- instruction table, currently unfiltered

This means the static instruction metadata above feeds the runtime descriptor that later parser/assembler/disassembler code consumes.

**Risks**
- `build_insn_table` intentionally includes all instructions, even if unsupported by selected mach/ISA. The comment admits this can turn feature checking into a later-stage responsibility.
- That same comment notes a real edge: unsupported instructions may still need hardware/operand entries that were filtered out, so parsing can become inconsistent.
- `mep_cgen_cpu_open` silently ignores an unknown `CGEN_CPU_OPEN_BFDMACH` name; if no mach gets set, the later default is “all machs”, which can hide caller mistakes.
- Endianness is mandatory; omission aborts the process instead of returning an error.
- `mep_cgen_cpu_close` frees regex state and table allocations, but in the visible code it does not free `cd->isas` after `cgen_bitset_copy(isas)`, which looks like a leak unless ownership is handled elsewhere.
- `init_tables()` is currently empty, so any future one-time setup must be added carefully to preserve thread/process assumptions around static `init_p`.

**Study notes**
- The instruction table is best read as schema data, not hand-written logic. The naming convention carries most semantics: suffixes `.b/.h/.w`, `u` for unsigned variants, `a1` for accumulator-like forms, `P0/P1/P0S` for slot legality.
- The runtime code is small but important: it shows exactly which dimensions are filtered (`hw`, `operand`) and which are not (`insn`).
- If researching behavior bugs, start from `mep_cgen_rebuild_tables`: it is the point where ISA/mach selection becomes concrete runtime state.
