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
