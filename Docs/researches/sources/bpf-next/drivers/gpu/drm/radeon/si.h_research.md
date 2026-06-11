# Research: sources/bpf-next/drivers/gpu/drm/radeon/si.h

Source group: `group-001796-4993da402cbd`
Grouped report: `Docs/researches/groups/group-001796-4993da402cbd_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si.h`
Purpose: minimal private header exporting SI-specific helpers used across translation units.

Important symbols/configuration:
- Declares only cross-file SI entrypoints:
  - `si_mc_load_microcode`
  - `si_gpu_check_soft_reset`
  - `si_vram_gtt_location`
  - `si_rlc_reset`
  - `si_init_uvd_internal_cg`
  - `si_get_csb_size`
  - `si_get_csb_buffer`

Dependencies/integration role:
- Forward-declares `struct radeon_device` and `struct radeon_mc`, keeping include weight low.
- Shared by `si.c` and `si_dma.c`; visible usage in the prompt includes DMA lockup detection via `si_gpu_check_soft_reset()`.

Risks:
- Very small API surface means omissions can force unrelated files to include `si.c` internals indirectly elsewhere.
- No comments describing call-order or preconditions; users of these declarations must know SI lifecycle expectations from implementation.

Study notes:
- Treat this as the public subset of SI internals. The declared functions mark the parts intentionally reused outside `si.c`.
