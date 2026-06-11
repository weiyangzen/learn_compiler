# Research: sources/binutils-gdb/opcodes/frv-desc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/frv-desc.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/frv-desc.c/chunk-5facd6b083d2-00001-of-00002_research.md` |
| 2 | 262144-325331 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/frv-desc.c/chunk-5facd6b083d2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5facd6b083d2-00001-of-00002`

## `sources/binutils-gdb/opcodes/frv-desc.c`

**Purpose.** Partial view of a machine-generated CGEN descriptor for the FR-V backend. This file is mostly declarative metadata: ISA/machine variant definitions, attribute vocabularies, register-name encodings, hardware kinds, bitfield layouts, operand wiring, and the beginning of the instruction descriptor table.

**Important symbols/configuration.**
`bool_attr`, `MACH_attr`, `ISA_attr`, `UNIT_attr`, and the `FR400/450/500/550_MAJOR_attr` tables define the attribute enums that later tables reference. `frv_cgen_ifield_attr_table`, `frv_cgen_hardware_attr_table`, `frv_cgen_operand_attr_table`, and `frv_cgen_insn_attr_table` expose which attributes are legal on fields, hardware, operands, and instructions. `frv_cgen_isa_table` shows one ISA (`frv`), while `frv_cgen_mach_table` gates support by machine variant (`frv`, `fr550`, `fr500`, `tomcat`, `fr400`, `fr450`, `simple`).

`frv_cgen_opval_*` keyword tables are the assembler/disassembler name-to-number maps. Visible sets cover general registers (`gr0`..`gr63`, plus `sp`/`fp` aliases), floating registers, coprocessor registers, a very large special-register namespace, accumulators, condition-code registers, and suffix-like pseudo-keywords such as `h_pack` (`""`, `.p`, `.P`) and branch hint encodings. `frv_cgen_hw_table` binds those keyword spaces to CGEN hardware kinds and tags some as `VIRTUAL`, `PROFILE`, `PC`, etc.

`frv_cgen_ifld_table` defines actual instruction bitfields: opcode slices, register fields, immediates, branch labels, split special-register encodings, and reserved/null fields. Multi-part encodings are made explicit via `FRV_F_U12_MULTI_IFIELD`, `FRV_F_SPR_MULTI_IFIELD`, and `FRV_F_LABEL24_MULTI_IFIELD`. `frv_cgen_operand_table` then maps user-visible operands onto hardware kinds and ifields, including semantic-only operands like `pc`, PSR/BPSR/TBR subfields, relocation annotations, and PC-relative labels. The visible start of `frv_cgen_insn_table` shows how each mnemonic is tagged with width, machine mask, execution unit, major decode class, and flags such as `CONDITIONAL`, `NON_EXCEPTING`, `FR_ACCESS`, `PRIVILEGED`, `UNCOND_CTI`, `COND_CTI`, and `AUDIO`.

**Dependencies and integration role.** The file depends on FR-V-specific declarations from `frv-desc.h` and `frv-opc.h`, plus generic binutils/CGEN infrastructure from headers like `bfd.h`, `opintl.h`, `libiberty.h`, and `xregex.h`. Its role is to supply the canonical FR-V opcode schema consumed by assembler/disassembler infrastructure: register parsing, operand encoding/decoding, instruction availability by CPU variant, and instruction classification all flow from these tables rather than handwritten logic in this file.

**Risks.** This is generated data, so hand edits are brittle and likely to be overwritten. The visible content is dense and duplication-heavy, which makes generator/spec mismatches hard to spot by inspection. One visible anomaly worth verifying against the generator/spec is the `frv_cgen_opval_spr_names_entries` block around `edr33`..`edr36`, where encodings appear out of order and `1636` is duplicated. Variant masks and execution-unit tags are also easy to misread because correctness depends on many parallel tables staying aligned.

**Study notes.** Treat this file as the FR-V backend’s data model, not its behavior. To understand any mnemonic, trace in this order: instruction entry -> operand IDs -> ifield definitions -> hardware keyword table. The visible instruction table already covers the main encoding families: integer ALU, condition-code variants, loads/stores, branches/jumps, traps/control ops, cache/TLB ops, register-clearing/commit ops, and early floating-point conversions/moves/math. This chunk is incomplete, so the full instruction inventory and any helper routines beyond these tables are not visible here.

### Chunk 2: `chunk-5facd6b083d2-00002-of-00002`

## `sources/binutils-gdb/opcodes/frv-desc.c`

This chunk is the tail of FR-V CGEN-generated opcode metadata plus the runtime table-construction path used by `frv_cgen_cpu_open()`. The large static table entries describe many 32-bit FR-V instructions, especially floating-point (`fadds`, `cfdivs`, `fdmuls`, `fnop`) and media/DSP-style ops (`mand`, `mmulhs`, `mclracc`, `mcop1`). Each entry ties an instruction enum such as `FRV_INSN_FADDS` to printed names, width, attribute flags, machine masks, execution-unit tags (`UNIT_FMALL`, `UNIT_FM01`, `UNIT_MDUALACC`, etc.), and per-core major-class metadata (`FR400_MAJOR_*`, `FR450_MAJOR_*`, `FR500_MAJOR_*`, `FR550_MAJOR_*`).

Important visible symbols and behavior:
- `A(CONDITIONAL)`, `A(NON_EXCEPTING)`, `A(PRESERVE_OVF)` annotate semantic/scheduling traits for selected opcodes.
- `lookup_mach_via_bfd_name()` maps a BFD machine name to a `CGEN_MACH` entry by `bfd_name`.
- `build_hw_table()` and `build_operand_table()` allocate sparse arrays indexed by enum value and keep only entries whose MACH attribute matches `cd->machs`.
- `build_ifield_table()` just points `cd->ifld_table` at the static FR-V field table.
- `build_insn_table()` deliberately includes all instructions, not just those for the selected mach/ISA; the comment explains this preserves better diagnostics like “unsupported by mach” instead of collapsing to “unknown insn”.
- `frv_cgen_rebuild_tables()` derives instruction-size metadata from selected ISAs, validates `insn_chunk_bitsize` consistency across selected machs, then rebuilds hw/ifield/operand/insn tables.
- `frv_cgen_cpu_open()` parses varargs `CGEN_CPU_OPEN_*` options, defaults unspecified machs to all machs, always enables base mach bit `1`, requires explicit endianness, installs `frv_cgen_rebuild_tables`, and disables signed overflow by default.
- `frv_cgen_cpu_close()` releases compiled regex state on macro/insn tables and frees all allocated tables.

Dependencies and integration role:
- Depends on CGEN core types/tables/macros: `CGEN_CPU_TABLE`, `CGEN_MACH`, `CGEN_HW_ENTRY`, `CGEN_OPERAND`, `CGEN_IBASE`, `CGEN_INSN`, `CGEN_BITSET`, `cgen_bitset_contains`, `cgen_bitset_copy`, `CGEN_*_ATTR_VALUE`.
- Uses libc/runtime helpers: `strcmp`, `memset`, `fprintf`, `fputc`, `abort`, `free`, `regfree`, and allocator `xmalloc`.
- This code is the machine-description bridge between static FR-V opcode data and consumers such as assembler/disassembler/simulator paths that need a configured `CGEN_CPU_DESC`.

Risks and study notes:
- Unknown `CGEN_CPU_OPEN_BFDMACH` names are silently ignored; if no other mach is set, the later “machs == 0 means all” fallback can accidentally open an all-mach descriptor.
- `build_insn_table()` intentionally keeps unsupported instructions visible, but comments acknowledge a mismatch risk: parsing may need hardware/operand entries that were filtered out.
- Sparse `hw_table.entries` and `operand_table.entries` can contain holes; downstream code must tolerate null slots.
- `frv_cgen_rebuild_tables()` aborts on conflicting `insn_chunk_bitsize` values or missing endianness, so configuration errors are fatal rather than recoverable.
- `init_p` is a simple static one-time guard with no synchronization visible in this chunk.
