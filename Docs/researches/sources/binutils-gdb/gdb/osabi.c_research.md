# Research: sources/binutils-gdb/gdb/osabi.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/osabi.c`
Purpose: manages OS ABI detection and handler registration: user override state, ABI sniffers, handler lookup, ELF note-based detection, and the `set/show osabi` command. Important symbols: `gdbarch_register_osabi`, `gdbarch_register_osabi_sniffer`, `gdbarch_lookup_osabi`, `gdbarch_init_osabi`, `generic_elf_osabi_sniffer`, `generic_elf_osabi_sniff_abi_tag_sections`, and state variables `user_osabi_state/user_selected_osabi`. Dependencies/integration: interacts with BFD arch/flavour info, ELF headers/notes, gdbarch creation, current inferior updates, and CLI command registration. Risks/study notes: sniffer ordering matters; “specific” vs wildcard sniffers have conflict rules; OSABI selection can come from ELF `EI_OSABI`, note sections, or user override, so debugging mismatches requires tracing that precedence.
