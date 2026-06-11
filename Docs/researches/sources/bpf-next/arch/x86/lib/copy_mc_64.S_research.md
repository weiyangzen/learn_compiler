# Research: sources/bpf-next/arch/x86/lib/copy_mc_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/copy_mc_64.S`
64-bit assembly backend for recoverable machine-check-aware copies. Under `CONFIG_X86_MCE`, `copy_mc_fragile` avoids fast-string behavior, aligns source to 8-byte boundaries, copies in byte/word phases, and distinguishes read vs write fault fixups; `copy_mc_enhanced_fast_string` uses `rep movsb` with extable recovery and returns bytes remaining. Dependencies are extable types like `EX_TYPE_DEFAULT_MCE_SAFE` and the C helper `copy_mc_fragile_handle_tail`. Study note: the read/write fixup asymmetry is the key detail; write faults fall back to byte probing, while read faults return remaining length directly.
