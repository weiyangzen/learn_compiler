# Research: sources/bpf-next/arch/s390/include/asm/vdso/processor.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vdso/processor.h`
Defines VDSO-local `cpu_relax()` as a compiler barrier. This is intentionally minimal and avoids deeper kernel dependencies.
