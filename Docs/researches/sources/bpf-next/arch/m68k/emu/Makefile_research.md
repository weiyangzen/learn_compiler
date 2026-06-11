# Research: sources/bpf-next/arch/m68k/emu/Makefile

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/emu/Makefile`
Small Kbuild file for ARAnyM/native-feature support. It always builds `natfeat.o` and conditionally adds block, console, and ethernet emulation drivers via `CONFIG_NFBLOCK`, `CONFIG_NFCON`, and `CONFIG_NFETH`. Study note: this directory is feature modularization rather than platform boot code.
