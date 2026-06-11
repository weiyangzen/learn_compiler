# Research: sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_if.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_if.c`
- Purpose: generation-3 core auxiliary-driver binding for IDPF/IIDC devices, including virtual-channel setup, MMIO region mapping, reset/event handling, and control-plane-only probe/remove.
- Important symbols: `ig3rdma_vchnl_init()` initializes shared virtual-channel state and may downgrade/adjust `hw_rev`; `ig3rdma_cfg_regions()` maps the RDMA region and records extra memory windows; `ig3rdma_core_probe()` sets up `irdma_pci_f`, runs `irdma_ctrl_init_hw()`, and enables the vport device.
- Dependencies: uses `main.h`, `ig3rdma_hw.h`, and `<linux/net/intel/iidc_rdma_idpf.h>`; relies on shared virtual-channel helpers like `irdma_sc_vchnl_init()`.
- Integration role: unlike gen1/gen2, this path only brings up the core RDMA control function. Runtime per-vport device creation is handled separately in `main.c`.
- Risks/study notes: cleanup order matters because region mappings, workqueues, and vchnl mutexes are created before shared control-plane init. `ig3rdma_vchnl_send_sync()` marks `vchnl_up = false` on timeout, which likely cascades through many later control operations.
