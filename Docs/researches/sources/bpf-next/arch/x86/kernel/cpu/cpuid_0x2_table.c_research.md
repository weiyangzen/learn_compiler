# Research: sources/bpf-next/arch/x86/kernel/cpu/cpuid_0x2_table.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/cpuid_0x2_table.c`
- Purpose: static decoder table for legacy Intel CPUID leaf `0x2` cache and TLB descriptors.
- Important symbols: `cpuid_0x2_table[256]` plus helper macros `CACHE_ENTRY` and `TLB_ENTRY`. Entries map descriptor bytes to cache type/size or TLB type/entry count.
- Integration role: `common.c` and `cacheinfo.c` use this table in the old Intel fallback path when deterministic cache parameters from CPUID leaf `0x4` are unavailable.
- Dependencies: relies on `struct leaf_0x2_table` and cache/TLB enum values from x86 CPUID headers plus `linux/sizes.h` for readable cache sizes.
- Risks: pure data, but correctness matters because descriptor misdecoding would skew reported cache sizes or TLB capacities on older CPUs. The table intentionally mixes cache and TLB meanings by descriptor index.
- Study notes: this is reference data, not control flow. It is most useful when following `intel_cacheinfo_0x2()` or TLB-detection logic elsewhere.
