# Research: sources/bpf-next/arch/arm/include/asm/vdso/vsyscall.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/vdso/vsyscall.h`
Purpose: ARM hook to synchronize updated VDSO time-data pages with dcache. Key symbols/config: `__arch_sync_vdso_time_data()` calls `flush_dcache_page(virt_to_page(vdata))`, then includes generic vsyscall helpers. Dependencies/integration: used when kernel updates VDSO shared data. Risks/study notes: flushing here reflects ARM’s non-coherent userspace visibility concerns.
