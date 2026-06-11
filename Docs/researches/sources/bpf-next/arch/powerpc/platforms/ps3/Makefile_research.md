# Research: sources/bpf-next/arch/powerpc/platforms/ps3/Makefile

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/Makefile`
Purpose: build composition for the PS3 platform subtree. Important configuration edges are unconditional core objects (`setup.o`, `mm.o`, `htab.o`, `interrupt.o`, `device-init.o`) and conditional additions for early GELIC debug, SMP, and SPU support.

Integration role: this is the authoritative visibility map for the PS3 subset in this prompt. Study note: `hvcall.o` plus `exports.o` are both always built, showing the LV1 hypercall layer is fundamental rather than optional.
