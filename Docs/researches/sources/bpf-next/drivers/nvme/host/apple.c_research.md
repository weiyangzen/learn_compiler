# Research: sources/bpf-next/drivers/nvme/host/apple.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/host/apple.c`
- Purpose: Apple ANS2 platform NVMe host driver with RTKit/SART/NVMMU integration, custom queue submission/completion, reset, power-domain, and suspend/resume handling.
- Important symbols/config: hardware descriptors `apple_nvme_t8015_hw`/`apple_nvme_t8103_hw`; queue structures, `apple_nvmmu_tcb`, PRP setup helpers, submission paths `apple_nvme_submit_cmd_t8015()`/`_t8103()`, reset path `apple_nvme_reset_work()`, and probe/remove/shutdown PM hooks.
- Dependencies/integration: deeply tied to generic NVMe host core (`nvme_ctrl`, blk-mq, request completion), Apple RTKit and SART subsystems, platform MMIO resources, and device-tree compatibles. It uses one admin and one I/O queue, with special tag-space/NVMMU constraints.
- Risks/study notes: controller behavior differs sharply by SoC generation (`has_lsq_nvmmu`); command tags are shared across queues on newer hardware, so reserved tags and queue depths are tightly managed. Error recovery is reset-centric since command abort is unsupported, and the driver explicitly warns RTKit crash is effectively unrecoverable without reboot.
