# Research: sources/bpf-next/arch/csky/kernel/vdso.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vdso.c`
Builds a page list for the embedded vDSO image and maps it into each process with `arch_setup_additional_pages`. It records `mm->context.vdso` before installing a `[vdso]` special mapping so perf/vma naming works. Integration is signal return and userspace fastpath infrastructure; risk is low, but the mapping lifetime and page count depend on linker-generated `vdso_start/end`.
