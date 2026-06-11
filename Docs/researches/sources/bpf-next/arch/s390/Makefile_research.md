# Research: sources/bpf-next/arch/s390/Makefile

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/Makefile`
- Purpose: architecture-wide build flags and boot/prepare targets for s390.
- Important symbols/config: sets ELF mode (`elf64_s390`), PIC defaults, decompressor-specific flags, minimum machine tuning flags from `CONFIG_MARCH_*`, optional expoline/hotpatch/FTRACE integration, stack-protector flags, and targets such as `bzImage`, `zfcpdump`, and `vdso_prepare`.
- Dependencies: compiler/assembler/linker feature tests, Kconfig-selected march/mtune/expoline options, and boot/syscall/tool subtrees.
- Integration/risk/study notes: this file is heavily toolchain-sensitive; it also defines the decompressor compilation environment, so mismatches here can break very early boot rather than normal kernel runtime.
