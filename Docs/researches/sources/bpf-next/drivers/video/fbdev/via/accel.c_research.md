# Research: sources/bpf-next/drivers/video/fbdev/via/accel.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/accel.c`
- Purpose: Implements VIA hardware 2D engine setup, engine reset, bitblt submission, cursor/VQ reservation, and idle waiting.
- Important symbols/configuration: `viafb_set_bpp()` programs `VIA_REG_GEMODE`; `hw_bitblt_1()` and `hw_bitblt_2()` are chip-family-specific blit command emitters; `viafb_setup_engine()` picks the correct blit backend from `gfx_chip_name` and carves VRAM for cursor/VQ/camera; `viafb_reset_engine()` initializes engine/VQ/cursor registers; `viafb_wait_engine_idle()` busy-waits on status bits.
- Dependencies: MMIO engine base from `via-core`/shared device state, register constants from `accel.h`, chip IDs from `chip.h`, and shared per-device state in `struct viafb_par`.
- Integration role: This is the acceleration backend that other VIA fbdev code can call through `shared->hw_bitblt`, and it also reserves framebuffer subregions needed by cursor and command queue features.
- Risks: Heavy reliance on magic register layouts and bit encodings; no visible locking around engine submission; `fbmem_free` is decremented for cursor/VQ/camera without visible underflow checks; busy-wait loops can spin until `MAXLOOP` and only log on failure.
- Study notes: The important split is old engine layout (`hw_bitblt_1`) vs M1/VX layout (`hw_bitblt_2`). `viafb_setup_engine()` is the entry point that binds those implementations into the larger driver.
