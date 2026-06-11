# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_res.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_res.c`
Purpose: ENIC resource/control-plane glue for reading firmware config, issuing NIC/VLAN/RSS devcmds, sizing queues, allocating queue/CQ/interrupt objects, and selecting extended CQ entry size.
Important symbols/configuration: `enic_get_vnic_config()` pulls `struct vnic_enet_config` fields via `vnic_dev_spec()`, clamps WQ/RQ/CQ sizes, aligns WQ/RQ counts to 32, bounds MTU and interrupt coalescing. `enic_get_res_counts()` snapshots firmware-advertised resource counts and detects admin-channel presence. `enic_init_vnic_resources()` wires RQ/WQ to CQ indices and CQs to interrupt vectors based on `VNIC_DEV_INTR_MODE_*`. `enic_alloc_vnic_resources()` picks RQ CQ descriptor size from `enic->ext_cq`, allocates WQ/RQ/CQ/INTR rings, and hooks legacy PBA for INTx. `enic_ext_cq()` capability-probes `CMD_CQ_ENTRY_SIZE_SET`, chooses highest supported size via `fls(a1) - 1`, and programs hardware.
Dependencies/integration: built on `vnic_dev_cmd/spec/get_res_count/get_intr_mode`, `vnic_{wq,rq,cq,intr}_{alloc,init,free}`, descriptor structs from `*_enet_desc.h`, and ENIC-local constants/macros from `enic.h`/`enic_res.h`.
Risks: `enic_ext_cq()` chooses the highest set CQ size bit without validating against driver-side consumers beyond known enums; unexpected firmware bitmaps would be risky. Queue-count/resource-count trust is firmware-driven. `CMD_NIC_CFG_CHK` is only used when UDP RSS bits are requested, so other invalid NIC config combinations may rely on firmware silently accepting them.
Study notes: this file defines the central queue topology assumptions: RQ CQs occupy `[0..rq_count-1]`, WQ CQs occupy `[rq_count..rq_count+wq_count-1]`, and MSI-X IO interrupts are one-per-CQ while MSI/INTx collapse to interrupt 0.
