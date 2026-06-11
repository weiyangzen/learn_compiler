# Research: sources/binutils-gdb/gdb/i386-darwin-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/i386-darwin-tdep.c`
- Purpose: Darwin/i386 ABI overlay covering thread-state register offsets, signal-frame interpretation, Darwin-specific dummy-call argument layout, DWARF signal-frame classification, long-double sizing, and Mach-O OSABI sniffing.
- Important symbols: `i386_darwin_thread_state_reg_offset[]`; `i386_darwin_sigcontext_addr`; `darwin_dwarf_signal_frame_p`; `i386_darwin_arg_type_alignment`; `i386_darwin_push_dummy_call`; `i386_mach_o_osabi_sniffer`.
- ABI/configuration: enables SSE register set by expanding reg count to `I386_SSE_NUM_REGS`; Darwin dummy-call ABI aligns stack to 16 bytes and can pass up to four `__m128` vector args in MM/XMM-related registers; `long double` is 128 bits.
- Dependencies/integration: layers on generic `i386-tdep`, `i387-tdep`, Darwin solib ops, DWARF2 signal-frame hooks, and Mach-O BFD sniffing.
- Risks: argument marshalling has Darwin-specific vector/struct alignment rules and special register passing, so mistakes here would break inferior calls rather than passive debugging; signal-frame classification exists because Darwin’s DWARF CFI is only partial for sigtramps.
- Study notes: dummy-call code does a two-pass layout computation to satisfy Darwin alignment rules before writing memory/registers.
