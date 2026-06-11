# Research: sources/bpf-next/arch/sparc/boot/Makefile

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/boot/Makefile`
Purpose: boot image packaging rules for SPARC. Important symbols/config: host tool `piggyback`, targets `image`, `zImage`, `vmlinux.aout`, `uImage`, `tftpboot.img`; `ELFTOAOUT`; `ROOT_IMG`; separate SPARC64 gzip path vs SPARC32 strip/U-Boot path. Dependencies: `strip`, `objcopy`, `gzip`, host `piggyback`, optional U-Boot load/entry/flash config values. Integration role: transforms `vmlinux` into PROM/U-Boot/tftp-consumable artifacts. Risks/study notes: SPARC32 and SPARC64 packaging diverge sharply; `ROOT_IMG` is hardcoded to `/usr/src/root.img`, so `tftpboot.img` implicitly depends on host-local filesystem state.
