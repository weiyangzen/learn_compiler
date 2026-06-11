# Research: sources/bpf-next/drivers/video/fbdev/xilinxfb.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/fbdev/xilinxfb.c`
- Purpose: framebuffer driver for Xilinx TFT/LCD controller cores, supporting either direct bus-mapped registers or PPC DCR access.
- Important symbols/config: platform data `struct xilinxfb_platform_data` controls resolution, virtual resolution, optional preallocated fb physical address, and rotation; `BUS_ACCESS_FLAG`/`LITTLE_ENDIAN_ACCESS` select register access mode; fixed mode assumptions are 32-bit pixels with 640x480-style defaults.
- Dependencies: OF properties (`phys-size`, `resolution`, `virtual-resolution`, `rotate-display`, `xlnx,dcr-splb-slave-if`), optional `CONFIG_PPC_DCR`, DMA coherent allocation or direct `ioremap()` of supplied memory, fbdev core ops.
- Integration role: `xilinxfb_assign()` maps registers, allocates/maps framebuffer memory, detects endianness by readback of `REG_FB_ADDR`, enables the controller, fills `fb_info`, and registers the device.
- Risks: only simple truecolor mode is implemented; no mode switching/check_var path exists; endianness detection is heuristic; using caller-supplied `fb_phys` skips DMA allocation and assumes the memory is already suitable.
- Study notes: register interface is intentionally tiny: framebuffer base and control; virtual width can exceed visible width and drives `line_length`.
