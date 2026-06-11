# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fcoe.c

Source group: `group-002520-a53459f029a9`
Grouped report: `Docs/researches/groups/group-002520-a53459f029a9_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_fcoe.c`
- Purpose: optional FCoE offload support for ixgbe, including DDP setup/teardown, FCoE sequence offload on transmit, hardware queue/filter configuration, resource pool management, and FCoE-facing netdev helper APIs.
- Important symbols/configuration: DDP lifecycle is centered on `ixgbe_fcoe_ddp_setup()`, `ixgbe_fcoe_ddp_get()`, `ixgbe_fcoe_ddp_target()`, `ixgbe_fcoe_ddp()`, and `ixgbe_fcoe_ddp_put()`. `ixgbe_fso()` builds TX context descriptors for FCoE segmentation/offload. `ixgbe_configure_fcoe()` programs EtherType filters, FCoE/FIP queue steering, and FCoE RX control. Resource provisioning uses per-CPU DMA pools and one shared extra buffer (`ixgbe_setup_fcoe_ddp_resources()` / `ixgbe_free_fcoe_ddp_resources()`).
- Dependencies: depends on libfc/libfcoe/SCSI headers, DMA mapping APIs, ixgbe ring/resource helpers, and device-type-specific FCoE register interfaces. X550 has special DDP register paths and a different maximum DDP XID range.
- Integration role: this is the data-plane offload glue for FCoE-capable ixgbe devices. It ties storage stack requests to NIC DDP contexts and steers FCoE/FIP traffic onto dedicated queues when the feature is enabled.
- Risks: the DDP setup path has strict SG alignment/size rules and will silently fall back to non-DDP in many cases. The enable/disable reference counting is suspicious: `ixgbe_fcoe_enable()` increments `refcnt` before rejecting unsupported/already-enabled states, which can skew later disable behavior. The code is highly stateful around reset/down transitions, CPU-local pools, and hardware-specific invalidation semantics.
- Study notes: study this as three pieces: DDP context programming, TX offload framing (`ixgbe_fso()`), and feature enable/configure lifecycle. The X550-vs-older split is important because register programming and DDP limits differ materially.
