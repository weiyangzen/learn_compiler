# Research: sources/binutils-gdb/opcodes/mep-desc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/mep-desc.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/mep-desc.c/chunk-dfcddcbde703-00001-of-00002_research.md` |
| 2 | 262144-356703 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/mep-desc.c/chunk-dfcddcbde703-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-dfcddcbde703-00001-of-00002`

## `sources/binutils-gdb/opcodes/mep-desc.c`

This chunk is the generated CGEN descriptor body for the Toshiba/MeP target in `opcodes`. It is data-heavy rather than algorithmic: it publishes the target’s canonical metadata for attributes, register names, hardware kinds, instruction fields, operands, and a large prefix of the instruction catalog. The file header explicitly says “DO NOT EDIT” and “MACHINE GENERATED WITH CGEN”, so its role is to materialize architecture description inputs into tables consumed by assembler/disassembler and related binary tools.

Important visible symbols are the exported descriptor tables and keyword maps:
- Attribute tables: `mep_cgen_ifield_attr_table`, `mep_cgen_hardware_attr_table`, `mep_cgen_operand_attr_table`, `mep_cgen_insn_attr_table`.
- Variant tables: `mep_cgen_isa_table` and `mep_cgen_mach_table`, covering `mep`, `h1`, `c5`, plus coprocessor ISA extensions like `ext_cop1_16` through `ext_cop1_64`.
- Register/keyword maps: `mep_cgen_opval_h_gpr`, `mep_cgen_opval_h_csr`, `mep_cgen_opval_h_cr64`, `mep_cgen_opval_h_cr`, `mep_cgen_opval_h_ccr`, and IVC2-specific variants. These define assembler spelling and numeric encoding for GPRs, CSRs, coprocessor registers, aliases like `$fp/$sp/$gp`, and wide CCR banks.
- Structural tables: `mep_cgen_hw_table`, `mep_cgen_ifld_table`, `mep_cgen_operand_table`, and the partial `mep_cgen_insn_table`. These bind symbolic operands to bitfields, hardware classes, sign/align/address semantics, optional ISA flags, execution slots, and latency.

Dependencies are all on CGEN/binutils infrastructure visible in the includes: `mep-desc.h` and `mep-opc.h` supply target enums and operand/instruction IDs; `bfd.h`, `opintl.h`, `libiberty.h`, and `xregex.h` are standard binutils support headers; CGEN types/macros such as `CGEN_ATTR_ENTRY`, `CGEN_HW_ENTRY`, `CGEN_IFLD`, `CGEN_OPERAND`, `CGEN_IBASE`, `CGEN_ASM_KEYWORD`, and per-table `A(...)` bit helpers drive the schema. Integration-wise, this file is effectively the MeP target database: other opcode/binutils/GDB components can look up encodings, decode fields, print registers, determine whether an insn is relaxable/volatile/alias/optional, and respect machine/slot constraints without hardcoding those rules elsewhere.

The chunk shows several ABI/binary-tooling-relevant patterns worth studying:
- Split and virtual fields are explicit. Examples: `MEP_F_CSRN`, `MEP_F_CRNX`, `MEP_F_24S5A2N`, `MEP_F_CALLNUM`, and IVC2 forms are built from `CGEN_MAYBE_MULTI_IFLD` arrays, so some logical operands are stitched across discontiguous instruction bits.
- Operand metadata carries relocation and address semantics directly, e.g. `PCREL_ADDR`, `ABS_ADDR`, `RELAX`, `SIGNED`, align factors, and label-vs-integer `CDATA_*` classification. This is where branch offsets and aligned immediates become tool-visible.
- Instruction attributes encode behavior for tooling, not just syntax: `RELAXABLE`, `COND_CTI`, `UNCOND_CTI`, `MAY_TRAP`, `VOLATILE`, `NO_DIS`, `ALIAS`, `OPTIONAL_*`, `VLIW_*`, and slot masks like `SLOTS_CORE`, `SLOTS_C3`, `SLOTS_P0`, `SLOTS_P0S`, `SLOTS_P1`.
- The visible instruction set spans scalar core ops, memory ops, control-flow, CSR access, optional bit/mul/div/debug/LDZ/ABS/AVE/MINMAX/CLIP/SAT extensions, and extensive coprocessor/vector forms for C3/P0/P1 slot classes.

Risks and caveats from this chunk:
- Manual edits are unsafe; regeneration will overwrite them.
- Because the logic is table-driven, small descriptor mistakes can systematically break assembly, disassembly, relocation handling, or simulator/GDB understanding across many instructions.
- Alias and `NO_DIS` entries like `dsp0`/`dsp1` mean some instruction names exist only for assembly-side acceptance, not normal disassembly.
- Slot/optional-feature flags are easy places for target mismatches: a wrong `OPTIONAL_CP_INSN`, `MACH_C5`, or slot mask would cause valid code to be rejected or invalid code accepted.
- This is only the first chunk of the file; the instruction table is truncated mid-entry, so conclusions should be limited to the visible prefix.

Study notes:
- Read this as schema output, not hand-authored logic.
- Start from `mep_cgen_operand_table` to understand how syntax maps to bitfields; then use `mep_cgen_ifld_table` for exact bit positions/widths.
- For control-flow and relocation behavior, focus on operand attributes (`pcrel*`, `pcabs*`, aligned immediates) and insn flags like `RELAXABLE`.
- For coprocessor/VLIW work, the key fields are `CPTYPE`, `CRET`, `SLOTS`, and the IVC2/C3/P0/P1-specific register and operand definitions.

### Chunk 2: `chunk-dfcddcbde703-00002-of-00002`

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
