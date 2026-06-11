# Research: sources/bpf-next/arch/mips/include/asm/vdso/processor.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vdso/processor.h`
- Defines `cpu_relax()` for VDSO/userspace spin loops.
- Special case: Loongson64 uses `smp_mb()` to flush the SFB write buffer; other CPUs use plain `barrier()`.
- Study note: this documents an architecture-specific forward-progress workaround exposed even in VDSO code.
