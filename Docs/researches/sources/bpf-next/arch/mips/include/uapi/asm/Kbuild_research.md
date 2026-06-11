# Research: sources/bpf-next/arch/mips/include/uapi/asm/Kbuild

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/Kbuild`
- UAPI build recipe declaring generated syscall-number headers for N32/N64/O32 and re-exporting generic `kvm_para.h`.
- Integration role: controls installed userspace headers during kernel header generation.
- Study note: this is build configuration, not runtime code, but it defines which ABI header artifacts userspace sees.
