# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_hqvdp.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_hqvdp.c`
Implements the HQVDP video plane backed by an XP70 coprocessor and firmware blob `hqvdp-stih407.bin`. The driver allocates two DMA command buffers (`NB_VDP_CMD=2`), boots firmware into PMEM/DMEM, configures RD/WR plug blocks, and posts command addresses through mailbox registers. `sti_hqvdp_atomic_check()` validates NV12 DMA backing, size/scaling limits, lazily boots the coprocessor, and registers a VTG callback; `sti_hqvdp_atomic_update()` fills a `sti_hqvdp_cmd`, selects LUT coefficients via `sti_hqvdp_update_hvsrc()`, posts the command, and arranges bottom-field follow-up for interlaced fb content. Dependencies: firmware loader, DMA API, VTG, compositor clocking, large LUT tables in `sti_hqvdp_lut.h`. Risks: firmware format is custom and minimally validated; command-slot exhaustion drops updates; interlaced handling depends on precise VTG event timing and mailbox state.
