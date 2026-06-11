# Research: sources/bpf-next/drivers/video/fbdev/omap/sossi.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/sossi.c`
Purpose: OMAP1 SoSSI external interface implementation used by external LCD controllers such as HWA742. It translates generic `lcd_ctrl_extif` timing/IO operations into SoSSI register programming and coordinates DMA-triggered data transfers with optional tearing-sync.

Important symbols/configuration: global `sossi` state holds base MMIO, functional clock, access timing tables, TE mode/line, DMA callback bridge, and pending-vsync count; `sossi_convert_timings()`/`sossi_set_timings()` map `extif_timings` into SoSSI TW0/TW1/div values; `sossi_write_command()`, `sossi_write_data()`, `sossi_read_data()` implement command/data phases; `sossi_transfer_area()` primes a DMA-backed pixel burst and optionally defers actual DMA start until TE IRQ; `sossi_dma_callback()` chains LCDC DMA completion back to higher layers; exported interface object is `omap1_ext_if`.

Dependencies/integration role: depends on `lcd_dma.c` exported APIs, `lcdc.h` DMA callback registration, OMAP clocks/MMIO, and external IRQ `fbdev->ext_irq` for TE matching. `hwa742.c` uses it through `lcd_ctrl_extif`.

Risks: singleton hardware state, direct MMIO ioremap, manual clock enable/disable around nearly every transfer, and some failure paths not fully unwound (`request_irq()` acquired in init, but cleanup does not free it); timing conversion rejects out-of-range values with `-1`, so upstream timing search is sensitive.

Study notes: the design is split cleanly: SoSSI handles bus semantics, LCD DMA supplies data, and the external controller driver decides windowing and TE policy.
