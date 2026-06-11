# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.h`
- Purpose: public VPU message/result and device-state declarations for MDP3.
- Important symbols: `enum mdp_ipi_result` mirrors firmware errno-like results; packed `mdp_ipi_init_msg` and `mdp_ipi_deinit_msg`; `struct mdp_vpu_dev` owns lock, SCP handle, completion, three shared DMA buffers, and last status.
- Dependencies/integration: includes `mtk-img-ipi.h` for frame/config ABI and `platform_device.h` for SCP-facing kernel types.
- Risks/study notes: fields like `work_addr` are `u32`, so the firmware-side ABI assumes 32-bit device addresses for those messages even though kernel DMA APIs use `dma_addr_t`.
