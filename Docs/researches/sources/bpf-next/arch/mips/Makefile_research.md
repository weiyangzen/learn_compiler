# Research: sources/bpf-next/arch/mips/Makefile

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/Makefile`
Main MIPS architecture makefile. It selects toolchain prefixes, ABI flags, endianness flags, CPU-specific `-march`/assembler options, firmware/driver subdirs, boot-image targets, generic defconfig generation, and install helpers.

Important symbols/config include `KBUILD_DEFCONFIG := 32r2el_defconfig`, `CONFIG_SYS_SUPPORTS_ZBOOT`, `CONFIG_32BIT`/`64BIT`, the numerous `cflags-*` feature probes, and the generic/legacy defconfig machinery at the end. Integration role is both build policy and boot artifact generation. Risks: many toolchain workarounds are there to preserve exact instruction addresses or linker behavior, so “cleanup” changes can silently break exception tables, relocations, or boot images.
