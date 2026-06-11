# Research: sources/bpf-next/arch/parisc/include/asm/kexec.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/kexec.h`
Defines kexec address limits, page size, arch tag, and the PA-specific `kimage_arch` fields for initrd and cmdline. Integration is with kexec loading; the visible risk is that `crash_setup_regs()` is just a stub here.
