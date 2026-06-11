# Research: sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-regs.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-regs.c`
- Purpose: register programming layer for CAMIF hardware reset, bus format, crop, DMA addresses, scaler, capture enable/disable, effects, test patterns, and debug dumps.
- Important symbols: `camif_hw_reset`, `camif_hw_set_source_format`, `camif_hw_set_camera_crop`, `camif_hw_set_output_dma`, `camif_hw_set_target_format`, `camif_hw_set_scaler`, `camif_hw_enable_capture`, `camif_hw_disable_capture`.
- Dependencies/integration: consumes `camif_dev/camif_vp` state from `camif-core.h` and register definitions/macros from `camif-regs.h`; all higher-level streaming code funnels through these helpers.
- Risks/study notes: `camif_get_dma_burst()` can leave burst values at zero after a warning if width/stride assumptions are violated. `camif_hw_enable_capture()` and `_disable_capture()` mutate the shared `camif->stream_count`, so caller locking discipline matters. Rotation registers are not visibly programmed here even though size/scaler code is rotation-aware.
