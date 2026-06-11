# Research: sources/bpf-next/arch/loongarch/Makefile

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/Makefile`
Purpose: LoongArch architecture build rules and compiler/linker flags. Key items: chooses default defconfig by host arch, determines output image type (`vmlinux.elf` vs EFI/zboot), configures cross-compile prefixes, ABI/ISA flags for 32/64-bit modes, relocation/explicit-reloc behavior, no-relax flags, objtool/jump-table handling, Rust target flags, relocatable/strict-align options, load address, extra libs/drivers, and `vdso_prepare`. Dependencies/integration: tightly coupled to Kconfig feature bits and boot image rules. Risks/study: this file defines critical codegen constraints; explicit-reloc and direct-access options materially affect assembly/link behavior.
