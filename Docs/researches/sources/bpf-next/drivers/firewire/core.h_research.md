# Research: sources/bpf-next/drivers/firewire/core.h

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core.h`
- Purpose: internal umbrella header for the FireWire core, defining controller-driver callbacks, shared constants, inline helpers, node representation, and cross-file function declarations.
- Important symbols: `struct fw_card_driver` is the key controller ABI; `struct fw_node` models topology with flexible `ports[]`; helpers such as `is_next_generation()`, `tcode_is_read_request()`, `cycle_time_to_ohci_tstamp()`, `is_in_fcp_region()`, and `fw_iso_mc_context_create()` encode important shared semantics.
- Dependencies: standard device/DMA/fs/xarray/mm types plus public FireWire kernel headers referenced indirectly by users of this header.
- Integration role: binds the FireWire core translation units together and defines the interface OHCI-like hardware drivers must implement.
- Risks: several semantics live only in comments here, notably DMA enable behavior, callback expectations, and node-generation ordering constraints. Misusing `node_id` with stale `generation` is a recurring correctness hazard acknowledged across the code.
- Study notes: `GAP_COUNT_MISMATCHED`, `BUS_MANAGER_ID_NOT_REGISTERED`, `LOCAL_BUS`, and physical/CSR range constants are core protocol glue used across topology, transaction, and bus-manager logic.
