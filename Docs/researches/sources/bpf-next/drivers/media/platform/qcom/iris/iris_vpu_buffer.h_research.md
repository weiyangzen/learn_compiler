# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_buffer.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_buffer.h`
- Purpose: constant table and inline sizing helpers for Iris VPU internal buffers, especially codec-specific line buffers, picture buffers, metadata, and alignment rules.
- Important symbols: many codec-specific size macros (`SIZE_H264D_HW_PIC_T`, `SIZE_H265D_ARP`, `SIZE_AV1D_PROB_TABLE`, `VP9_*`), global alignment/limit macros (`DMA_ALIGNMENT`, `HFI_ALIGNMENT_4096`, `MAX_WIDTH`, `MAX_HEIGHT`), and inline calculators like `size_h264d_lb_*()` and `size_av1d_lb_*()`.
- Dependencies/integration: relies on kernel math macros/types like `ALIGN`, `DIV_ROUND_UP`, `BIT`, `max`, `u32`, and on `enum iris_buffer_type` plus `struct iris_inst` for exported sizing/count APIs consumed elsewhere in the Iris driver.
- Risks/study notes: this header duplicates several AV1-related macros verbatim (`AV1D_LCU_MAX_SIZE_PELS`, `AV1D_LCU_MIN_SIZE_PELS`, `AV1D_MAX_TILE_COLS`, some `MAX_PE_*`), which is maintenance-risky; several AV1 helpers take unused parameters; buffer math is hardware-facing, so any off-by-alignment bug propagates into DMA layout and firmware contract failures.
