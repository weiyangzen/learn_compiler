# Research: sources/bpf-next/drivers/net/ethernet/sfc/net_driver.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/net_driver.h`
- Purpose: central public header for the sfc driver. It defines core constants, queue/channel/NIC data structures, feature flags, helper macros, and the large `struct efx_nic_type` vtable that binds hardware-specific implementations.
- Important symbols/configuration: `struct efx_nic` is the hub state object; `struct efx_tx_queue`, `efx_rx_queue`, and `efx_channel` are performance-sensitive queue layouts with cacheline placement annotations; `EFX_MAX_FRAME_LEN`, flow-control flags, PHY mode enums, and many inline helpers encode driver-wide semantics.
- Dependencies/integration/risk/study: nearly every file in this subset depends on it. It is ABI-relevant internally because field layout drives DMA/ring handling and callback contracts. Main study targets are `struct efx_nic_type` for architecture layering and the queue/channel structs for datapath ownership and locking expectations.
