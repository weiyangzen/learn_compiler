# Research: sources/bpf-next/include/video/maxinefb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/maxinefb.h`
Purpose: fixed address and register definitions for the DECstation 5000/xx onboard framebuffer and IMS332 controller. Important symbols are the KSEG1-mapped controller and framebuffer base addresses and the IMS332 register indices for cursor RAM and color palettes, with the comment that real offsets are register-number times four. Dependencies are MIPS-specific `KSEG1ADDR` from `asm/addrspace.h`; integration is board-local MMIO mapping; risks are hard-coded physical addresses and the easy-to-miss register-stride rule. Study note: the palette format comment (`0x00BBGGRR`) is one of the few semantic clues and should be carried forward when reading palette code.
