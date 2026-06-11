# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/Makefile

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/Makefile`
Build manifest for the x86 MTRR subsystem. It always builds `mtrr.o if.o generic.o cleanup.o`, and conditionally adds legacy vendor implementations (`amd.o cyrix.o centaur.o legacy.o`) on `CONFIG_X86_32`. Integration note: this expresses the split between generic Intel-style MTRRs and older non-generic vendor hardware. Risk is low, but it documents that legacy MTRR paths are effectively 32-bit-only.
