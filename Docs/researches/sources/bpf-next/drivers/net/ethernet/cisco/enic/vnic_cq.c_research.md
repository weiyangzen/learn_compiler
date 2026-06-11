# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_cq.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_cq.c`
Purpose: generic completion queue resource management for vNIC devices.
Important symbols/configuration: `vnic_cq_alloc_with_type()` hooks the MMIO control block via `vnic_dev_get_res()` and allocates a descriptor ring. `vnic_cq_init()` programs ring base/size and CQ control registers, including interrupt routing. `vnic_cq_clean()` resets software indices, MMIO head/tail/color, and clears the ring.
Dependencies/integration: depends on `vnic_dev` DMA-ring allocation and `struct vnic_cq_ctrl` MMIO layout.
Risks: no explicit hardware quiesce before reprogramming is visible here; callers must sequence disable/cleanup correctly.
Study notes: CQ setup is fully register-programmed here; higher ENIC layers only choose parameters.
