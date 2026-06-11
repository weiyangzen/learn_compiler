# Research: sources/bpf-next/arch/loongarch/include/asm/elf.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/elf.h`
Main LoongArch ELF ABI header. It defines ABI flag values, the full relocation namespace, regset/core-dump layouts, arch checks for 32/64-bit binaries, personality/VDSO setup, HWCAP/platform exposure, and ELF auxvec additions via `AT_SYSINFO_EHDR`. Integration spans exec, core dumps, module loading, and dynamic linking; the study priority is the split between ABI constants and runtime policy (`SET_PERSONALITY2`, `arch_check_elf`, `arch_setup_additional_pages`).
