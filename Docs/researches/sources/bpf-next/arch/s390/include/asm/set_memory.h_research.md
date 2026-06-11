# Research: sources/bpf-next/arch/s390/include/asm/set_memory.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/set_memory.h`
Defines flag bits and inline wrappers around `__set_memory()` for RO/RW/NX/X/4K transitions, plus direct-map helpers. It exposes both page-count APIs and pointer-range `__set_memory_*` forms for very large regions; note the comment that the pointer-range form exists partly to avoid >8TB limitations in the integer-count variant.
