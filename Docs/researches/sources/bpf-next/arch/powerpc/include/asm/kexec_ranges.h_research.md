# Research: sources/bpf-next/arch/powerpc/include/asm/kexec_ranges.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kexec_ranges.h`
Small interface for constructing/sorting crash-memory range lists. It exposes `MEM_RANGE_CHUNK_SZ` and operations on `struct crash_mem` such as `add_mem_range`, `remove_mem_range`, `get_*_memory_ranges`, and `sort_memory_ranges`. Integration role is likely shared utility for kexec-file/crashdump memory exclusion logic. Risk/study note: the header assumes `struct crash_mem` and `u64` are already visible; include ordering matters.
