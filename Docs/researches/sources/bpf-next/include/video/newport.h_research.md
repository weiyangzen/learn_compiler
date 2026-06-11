# Research: sources/bpf-next/include/video/newport.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/newport.h`
Purpose: full SGI Newport register model plus inline helpers for VC2, colormap, and XMAP programming. Important symbols are the volatile register types/unions, `struct newport_rexregs`/`newport_cregs`/`newport_regs`, the `newport_ctx` save image, DCB protocol constants, and inline helpers like `newport_vc2_set/get`, `newport_cmap_setaddr/setrgb`, `newport_wait`, `xmap9FIFOWait`, and `xmap9SetModeReg`. Integration role is direct programming of the REX engine and attached display-bus devices; risks are fixed-time polling loops, timing-sensitive DCB mode composition, and volatile MMIO access with no explicit memory barriers. Study note: read draw-engine state, config regs, and DCB external-device access as three separate concerns.
