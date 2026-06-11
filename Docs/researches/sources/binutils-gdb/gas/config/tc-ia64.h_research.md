# Research: sources/binutils-gdb/gas/config/tc-ia64.h

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-ia64.h`
- Purpose: target hook header wiring GAS core to the IA-64 backend implementation in `tc-ia64.c`, plus IA-64-specific unwind-record type definitions used by assembler/runtime object generation.
- Important configuration: endianness defaults depend on `TE_HPUX` (`TARGET_BYTES_BIG_ENDIAN`, `MD_FLAGS_DEFAULT`); target format comes from `ia64_target_format()`, arch is `bfd_arch_ia64`, `HOST_SPECIAL_INIT` is `ia64_init`, and many GAS hooks are redirected via macros (`md_finish`, `md_parse_name`, `TC_VALIDATE_FIX`, `MD_PCREL_FROM_SECTION`, `HANDLE_ALIGN`, etc.).
- Important symbols/types: `ia64_segment_info_type` stores per-section endian override; `ia64_fix` carries operand and byte-order metadata for a fixup; unwind constants `UNW_R*`, `UNW_P*`, `UNW_B*`, `UNW_X*`; enums/structs `unw_record_type`, `unw_r_record`, `unw_p_record`, `unw_b_record`, `unw_x_record`, `unwind_record`.
- Dependencies: pulls ISA/ELF definitions from `opcode/ia64.h` and `elf/ia64.h`; assumes many backend functions exist in `tc-ia64.c`; relies heavily on GAS frag/fix/symbol abstractions and BFD reloc codes.
- Integration role: declares all target-specific parsing, relocation, section, alignment, DWARF, relax, and symbol canonicalization hooks that GAS uses while assembling IA-64 objects.
- Risks: behavior is macro-dense and configuration-sensitive (`TE_HPUX`, `TE_VMS`); many invariants are enforced indirectly, e.g. `md_frag_check` requires code frags to land on 16-byte boundaries, and unimplemented long/short jump hooks hard-fail with `as_fatal`.
- Study notes: this file is the map of backend responsibilities. To understand IA-64 GAS behavior, follow the hook macros first, then the unwind record layouts and `TC_FORCE_RELOCATION_LOCAL` policy.
