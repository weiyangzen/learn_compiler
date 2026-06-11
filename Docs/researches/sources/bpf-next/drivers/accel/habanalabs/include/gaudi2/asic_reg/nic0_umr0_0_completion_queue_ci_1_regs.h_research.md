# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_umr0_0_completion_queue_ci_1_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_umr0_0_completion_queue_ci_1_regs.h`
Purpose: tiny auto-generated register map for one completion-queue consumer-index aperture.

Important symbols/configuration: `CQ_NUMBER` and `CQ_CONSUMER_INDEX`.

Dependencies: likely used with NIC/QPC/QM completion handling, but the file itself is isolated.

Integration role: provides a narrow MMIO window to advance or report a CQ consumer index for a specific UMR instance.

Risks: sparse aperture implies strong binding to a specific queue/address slice; wrong instance mapping would update the wrong CQ.

Study notes: treat this as a specialized MMIO doorbell/status window rather than a full functional block.
