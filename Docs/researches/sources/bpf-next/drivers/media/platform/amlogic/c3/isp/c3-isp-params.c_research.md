# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-params.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-params.c`
- Purpose: Metadata-output video node that accepts ISP parameter buffers from userspace, validates block layout, copies them into internal scratch storage, and programs ISP modules at frame boundaries.
- Important symbols/config: `union c3_isp_params_block` overlays all supported parameter block payloads. `c3_isp_params_handlers[]` maps block type to hardware writer for AWB gains/config, AE/AF config, post-gamma LUT, CCM, CSC, and BLC. `c3_isp_params_pre_cfg()` disables many unused ISP blocks and seeds hardware from the first queued params buffer before streaming.
- Dependencies/integration: Uses `v4l2_isp_params_validate_buffer*()` helpers and block-layout types from `linux/media/amlogic/c3-isp-config.h`. Shares IRQ/frame sequencing with `c3_isp_stats_isr()` and is triggered from `c3_isp_irq_handler()` on frame end. Buffers use `vb2_vmalloc_memops` and an internal `kvmalloc` scratch copy per queued buffer.
- Risks/study notes: `c3_isp_params_cfg_blocks()` trusts validated block sequencing and walks by `block->header.size`; malformed data would be dangerous without validator coverage. The ISR holds `buff_lock` while programming many registers, so long register sequences may increase interrupt latency. `ISP_LSWB_WB_GAIN2_IR_GAIN` is loaded from `gb_gain`, which may be intentional reuse or a hardware quirk worth verifying against docs.
