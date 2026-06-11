# Research: sources/bpf-next/include/video/tdfx.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/tdfx.h`
Register/bitfield header for 3Dfx Banshee/Voodoo3-era hardware, spanning core registers, 2D engine registers, DAC/video config bits, VGA ports, and private state structs (`banshee_reg`, `tdfx_par`, optional I2C channel wrapper). It integrates into `tdfxfb` and its DDC/I2C support; risks are mixed MMIO/VGA-port programming, optional `CONFIG_FB_3DFX_I2C` layout changes, and chip-specific assumptions encoded as bare bit masks.
