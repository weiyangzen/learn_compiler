# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/mem.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/mem.h`
Purpose: memory-layout constants for Loongson2E/2F. It defines `LOONGSON_HIGHMEM_START` and MMIO span endpoints based on CPU variant, integrating platform memory discovery with generic highmem and resource handling. Risks/study: the 2E vs 2F split is purely compile-time.
