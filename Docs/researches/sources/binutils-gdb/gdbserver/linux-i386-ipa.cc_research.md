# Research: sources/binutils-gdb/gdbserver/linux-i386-ipa.cc

Source group: `group-000406-3b6524db9c52`
Grouped report: `Docs/researches/groups/group-000406-3b6524db9c52_research.md`

## `sources/binutils-gdb/gdbserver/linux-i386-ipa.cc`
- Purpose: x86/Linux in-process agent support for tracepoints, not the normal remote-process target. It handles fast-tracepoint register decoding, trampoline buffer setup, and IPA target-description lookup.
- Important symbols/configuration: `i386_gdb_regnum`; `i386_ft_collect_regmap` mapping fast-tracepoint frame layout to GDB register order; `initialize_fast_tracepoint_trampoline_buffer`; `get_ipa_tdesc`; `alloc_jump_pad_buffer`.
- Dependencies: `tracepoint.h`, `gdbsupport/x86-xstate.h`, and x86 Linux tdesc helpers. It also depends on `/proc/sys/vm/mmap_min_addr` and executable `mmap`.
- Integration role: supplies regcache population from jump-tracepoint raw buffers, prebuilds all i386 IPA tdsecs from xstate bitmaps, and allocates code buffers for trampoline/jump-pad patching.
- Risks: trampoline setup explicitly wants RWX memory, including a `MAP_FIXED` allocation below 64 KiB, so hardened kernels may reject it. Raw register extraction uses direct casts from byte buffers, which assumes compatible alignment/endian/layout. `gdbserver_xmltarget` is only a compatibility placeholder.
- Study notes: the most ABI-relevant parts are the fast-tracepoint register map and the low-64K trampoline optimization. `get_ipa_tdesc` shows how the in-process agent chooses among x86 XSAVE-based register layouts.
