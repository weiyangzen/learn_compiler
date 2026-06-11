# Research: sources/bpf-next/tools/include/linux/gfp_types.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/gfp_types.h`
Purpose: full tool-side definition of GFP flag bits and common combinations. Important symbols: `___GFP_*` bit enum and masks, typed `__GFP_*` flags, `__GFP_BITS_SHIFT/MASK`, and presets like `GFP_KERNEL`, `GFP_ATOMIC`, `GFP_NOFS`, `GFP_HIGHUSER_MOVABLE`, `GFP_TRANSHUGE`. Dependencies/integration: depends on `linux/bits.h`; comments explicitly note synchronization with kernel trace/event decoders and perf kmem tooling. Risk/study note: bit positions are config-conditional (`CONFIG_KASAN_HW_TAGS`, `CONFIG_LOCKDEP`), so generated configs must stay consistent across producer and consumer builds.
