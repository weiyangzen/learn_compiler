# Research: sources/bpf-next/arch/loongarch/lib/clear_user.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/clear_user.S`
- Purpose: assembly implementation of `__clear_user`, with generic byte loop and 64-bit fast path for CPUs supporting unaligned access.
- Important symbols/config: `ALTERNATIVE` dispatches between `__clear_user_generic` and `__clear_user_fast` based on `CPU_FEATURE_UAL`; fast path uses jump-table style small-size handlers and exception-table fixups.
- Dependencies/integration: part of uaccess ABI, exported to the kernel; relies on LoongArch exception table machinery for fault recovery and returning the remaining byte count.
- Risks: correctness depends on exception fixup labels matching every faulting store site; optimized small-size cases use non-obvious stores like overlapping `st.w` patterns, so off-by-one mistakes would be subtle.
- Study notes: the return convention is “bytes not cleared”; large fixups fall back to byte stores after a fault, small fixups return through `.Lexit`.
