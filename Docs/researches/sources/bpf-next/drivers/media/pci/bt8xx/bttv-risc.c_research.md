# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-risc.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-risc.c`
- Purpose: builds BT848/BT878 RISC DMA programs, computes capture geometry, installs per-field/VBI jump hooks into the main DMA loop, and starts/stops DMA.
- Important symbols/config: `bttv_risc_packed`, `bttv_risc_planar`, `bttv_calc_geo`, `bttv_apply_geo`, `bttv_risc_init_main`, `bttv_risc_hook`, `bttv_buffer_risc`, `bttv_buffer_risc_vbi`, `bttv_buffer_activate_video`, `bttv_buffer_activate_vbi`, `bttv_set_dma`. `VCR_HACK_LINES` suppresses last lines when the VCR hack option is enabled.
- Dependencies: scatter-gather DMA from vb2-dma-sg, `btcx_riscmem_*`, TV norm/crop state from `bttv-driver.c`, and BT848 register layout.
- Integration role: `buf_prepare` in video/VBI queues calls the RISC builders; IRQ-side switch functions swap active hook targets and wake completed buffers; geometry programming writes the actual capture registers.
- Risks: this file encodes low-level hardware ABI. Off-by-one errors in `offset`, `padding`, field layout, or jump patching will corrupt DMA or reorder fields. The geometry path keeps old behavior for default crops, so there are two scaling models to understand.
- Study notes: start with `bttv_risc_init_main` to understand slot layout, then `bttv_buffer_activate_video`/`_vbi`, then one of the builders. `bttv_calc_geo_old` exists for historical compatibility, not just optimization.
