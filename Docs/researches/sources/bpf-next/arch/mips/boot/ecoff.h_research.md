# Research: sources/bpf-next/arch/mips/boot/ecoff.h

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/ecoff.h`
Purpose: host-side ECOFF format definitions used by MIPS boot image tooling. Important symbols: `FILHDR`, `SCNHDR`, `AOUTHDR`, magic values, `N_TXTOFF`/`N_DATOFF` macros. Integration: consumed by `elf2ecoff` build tool from the boot Makefile. Risks/study notes: structure layout and offset macros are ABI-sensitive; endianness magic values matter for correctly generating legacy bootable images.
