# Research: sources/bpf-next/arch/mips/include/asm/mach-malta/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-malta/spaces.h`
Purpose: Malta EVA-specific memory-map override. Under `CONFIG_EVA` it redefines `PAGE_OFFSET`, `PHYS_OFFSET`, `HIGHMEM_START`, and `__pa_symbol` to exploit board aliasing and avoid the I/O hole; otherwise it falls back to generic spaces. Risks/study: this is a subtle virtual/physical remapping contract that directly affects relocatability and memory layout.
