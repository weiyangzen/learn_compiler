# Research: sources/bpf-next/include/video/pmag-ba-fb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/pmag-ba-fb.h`
Purpose: resource layout for the DEC TURBOchannel PMAG-BA color framebuffer card. Important symbols are the fixed resource offsets for framebuffer, Bt459 RAMDAC, IRQ acknowledge, option ROM / Bt438 reset window, and the byte-wide Bt459 register offsets. Integration role is board-level address slicing for a driver that maps each functional block. Risk: the same `0x380000` region is documented both as ROM and Bt438 clock-chip reset, so access meaning depends on usage context. Study note: this header is pure address metadata.
