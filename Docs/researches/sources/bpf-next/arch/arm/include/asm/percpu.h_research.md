# Research: sources/bpf-next/arch/arm/include/asm/percpu.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/percpu.h`
Purpose: ARM per-CPU offset storage in TPIDRPRW instead of generic memory lookup. Key symbols/config: `set_my_cpu_offset()`, `__my_cpu_offset()`, `current_stack_pointer`, ARMv6/SMP alternative patching, and fallback behavior when `CONFIG_SMP` is off. Dependencies/integration: hooks generic percpu accessors; uses CP15 TPIDRPRW and altinstruction sections. Risks/study notes: the inline asm includes SMP-on-UP alternative paths and relocation-sensitive loads of `__per_cpu_offset`; very architecture-specific.
