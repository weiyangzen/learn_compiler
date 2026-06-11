# Research: sources/bpf-next/drivers/net/ethernet/emulex/benet/be_roce.h

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_roce.h`
- Purpose: shared ABI contract between benet and the external `ocrdma` RoCE driver.
- Important symbols/configuration: `BE_ROCE_ABI_VERSION`; `enum be_interrupt_mode`; `MAX_MSIX_VECTORS`; `struct be_dev_info` carrying MMIO/doorbell, PCI, netdev, MAC, family, and vector metadata; `struct ocrdma_driver` callback table; `enum be_roce_event` with `BE_DEV_SHUTDOWN`.
- Dependencies: includes Linux PCI/netdevice types only; implementation-side behavior comes from `be_roce.c` and the external consumer implementing `struct ocrdma_driver`.
- Integration role: defines the narrow interface that keeps RoCE support modular. `be_dev_info` is effectively the binary contract for handing NIC resources to the RDMA side.
- Risks: ABI versioning is manual and coarse; changing `struct be_dev_info` layout or semantics without bumping `BE_ROCE_ABI_VERSION` would break consumers. `MAX_MSIX_VECTORS` caps what can be exported even if hardware advertises more.
- Study notes: treat this as driver-to-driver ABI, not just an internal header. Any field change has cross-module compatibility impact.
