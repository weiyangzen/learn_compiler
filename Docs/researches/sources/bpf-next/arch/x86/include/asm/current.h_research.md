# Research: sources/bpf-next/arch/x86/include/asm/current.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/current.h`
- Purpose: fast `current` task retrieval for x86.
- Important symbols: per-CPU `current_task`, const-qualified alias `const_current_task`, `get_current()`, macro `current`.
- Dependencies/integration: chooses between segment-based fast access (`CONFIG_USE_X86_SEG_SUPPORT`) and regular percpu stable reads.
- Risks/study notes: the const-qualified alias is a linker trick; this is central hot-path ABI for all kernel code using `current`.
