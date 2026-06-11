# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.c`
- Purpose: SCP/VPU messaging and shared-memory management for MDP3 firmware-assisted processing.
- Important symbols: `mdp_vpu_shared_mem_alloc/free()` allocate WC DMA buffers for params/work/config; three IPI handlers complete a shared completion object; `mdp_vpu_dev_init()` performs a two-step INIT handshake to learn work size then provide DMA buffers; `mdp_vpu_process()` copies frame params into shared memory and sends `SCP_IPI_MDP_FRAME`.
- Dependencies/integration: uses SCP remoteproc/IPI APIs, `mdp_dev` ownership via `container_of`, and `img_ipi_frameparam`/`img_config` ABI structs.
- Risks/study notes: deinit only sends a message; shared memory is freed later by `mdp_video_device_release`; `mdp_vpu_sendmsg()` folds all nonzero firmware statuses to `-EINVAL` except a small init-time remap; all requests serialize on one completion and one mutex.
