# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils.h`
Purpose/symbols: Defines the ATL2 firmware shared-memory ABI: link/WoL/offload/cable-diag/counter/version/filter-capability structs, `fw_interface_in`, `fw_interface_out`, link-rate/host-mode constants, and firmware utility prototypes.
Dependencies/integration: Central schema used by `hw_atl2_utils_fw.c` for mailbox reads/writes and by higher layers for firmware capability/version interpretation.
Risks/study notes: This is ABI-critical layout code; heavy use of C bitfields and selective `__packed` means compiler layout assumptions matter, and study should focus on which substructures are treated as atomic vs block-read in firmware accessors.
