# Research: sources/bpf-next/arch/sh/Makefile

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/Makefile`
Main SH build logic and toolchain tuning. It chooses ISA/endianness flags, derives `KBUILD_IMAGE`, sets linker format/entry handling, includes CPU and board header paths, selects mach subdirs, and provides boot targets/`archhelp`; dependencies are heavily config-driven (`CONFIG_CPU_*`, `CONFIG_MCOUNT`, `CONFIG_DWARF_UNWINDER`, board configs). Integration role is the build-system backbone for SH; risks are compiler/binutils capability fallbacks and subtle flag differences across CPU families or endian modes. Study note: CPU subtype selection here directly shapes `-m*` codegen and assembler ISA tuning.
