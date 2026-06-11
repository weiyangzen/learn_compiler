# Research: sources/bpf-next/arch/s390/include/asm/vdso-symbols.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vdso-symbols.h`
Simple macro wrapper around generated vdso offsets: `VDSO_SYMBOL(tsk, name)` computes addresses from `mm->context.vdso_base`. The dependency on generated offsets means linker/build output defines this interface.
