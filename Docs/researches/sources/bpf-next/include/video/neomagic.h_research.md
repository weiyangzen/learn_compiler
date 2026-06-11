# Research: sources/bpf-next/include/video/neomagic.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/neomagic.h`
Purpose: NeoMagic framebuffer register/bit definitions and kernel-private saved state. Key symbols are the blitter and cursor constants, PCI chip IDs, the `Neo2200` volatile MMIO register struct, and `struct neofb_par`, which stores saved VGA/indexed-register state, panel centering/stretch registers, clock programming state, MMIO pointers, cursor metadata, and palette. Integration is direct neofb hardware/state management across multiple NeoMagic chips; risks are the visible lack of a header guard, exact-layout dependence of `Neo2200`, and the large mirrored register snapshot that makes save/restore ordering important. Study note: the split between legacy VGA state and MMIO `neo2200` state is the main architectural seam.
