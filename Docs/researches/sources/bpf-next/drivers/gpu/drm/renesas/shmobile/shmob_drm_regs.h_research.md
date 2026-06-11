# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_regs.h

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_regs.h`
- Purpose: register map and MMIO helper layer for the SH Mobile LCDC block.
- Important symbols: register/mask macros (`LDDFR`, `LDRCNTR`, `LDBCR`, `LDBnBSIFR(n)`, etc.), bank/mirror offsets, `lcdc_is_banked()`, `lcdc_write_mirror()`, `lcdc_write()`, `lcdc_read()`, `lcdc_wait_bit()`.
- Integration role: centralizes hardware addressing rules, especially “side B” mirrored/banked register behavior, so higher-level plane/CRTC code can write logical registers.
- Dependencies: Linux MMIO APIs (`iowrite32`, `ioread32`), jiffies-based timeout helpers, and `struct shmob_drm_device` for `mmio`.
- Risks: correctness depends on `lcdc_is_banked()` covering every duplicated register; omissions would silently program only one bank. `lcdc_wait_bit()` busy-waits for up to 5 ms and assumes register polling is safe in context.
- Study notes: this file is the ABI contract for the LCDC block; banked-register semantics are more important than the raw offsets.
