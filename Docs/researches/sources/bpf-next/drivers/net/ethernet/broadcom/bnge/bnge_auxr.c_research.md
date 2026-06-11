# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_auxr.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_auxr.c`
- Implements BNGE’s auxiliary-bus integration, apparently to expose RDMA/ROCE-facing resources from the Ethernet PF to another driver.
- Important symbols are `bnge_register_dev/unregister_dev`, `bnge_send_msg`, and the auxiliary-device lifecycle helpers (`bnge_rdma_aux_device_init/add/del/uninit`). `bnge_set_auxr_dev_info()` exports BAR, MSI-X, PF port, stats-size, and feature flags into `struct bnge_auxr_dev`.
- Depends on PCI driver data ownership, `bnge_auxr.h`, HWRM request helpers, kernel `auxiliary_bus`, and resource predicates like `bnge_aux_has_enough_resources()` not shown here. Integration role is sidecar capability sharing after PCI probe and before/after IRQ/netdev setup.
- Risks/study notes: lifetime is delicate because release frees nested allocations and clears `bd->auxr_dev`; `bnge_send_msg()` copies arbitrary HWRM payloads and trusts `resp_len` from firmware; resource registration is serialized with both `netdev_lock()` and a mutex, suggesting race sensitivity with netdev teardown/open.
