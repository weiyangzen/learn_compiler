# Research: sources/binutils-gdb/include/mach-o/loader.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/loader.h`
- Purpose: semantic constants for Mach-O headers, load commands, sections, symbols, dyld opcodes, and thread flavors.
- Important symbols/config: magic numbers and CPU/filetype enums, header flags, `bfd_mach_o_load_command_type`, section type/attribute enums, symbol `n_type`/`n_desc` bits, dyld rebase/bind/export opcodes, DATA_IN_CODE kinds, thread flavor enums.
- Dependencies/integration: pairs with `external.h` byte layouts; BFD decoders use these values after extracting integers from external structs.
- Risks: enum values are file-format ABI; some names overlap semantically (`N_DESC_DISCARDED` / `N_NO_DEAD_STRIP`, `N_WEAK_DEF` / `N_REF_TO_WEAK`) and require context-sensitive interpretation.
- Study notes: separate this file mentally into five domains: file identity, load commands, section flags, symbol flags, dyld compressed metadata.
