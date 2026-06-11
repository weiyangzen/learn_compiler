# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/internal.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/internal.h`
- Purpose: private declarations for internal MEI datapath helpers.
- Important symbols: `iwl_mei_rx_filter()` and `iwl_mei_add_data_to_ring()`.
- Dependencies: Ethernet/netdevice types and `sap.h` filter definitions.
- Integration role: internal split between MEI source files for RX filtering and ring-buffer/data-recording behavior.
- Risks/study notes: only prototypes are visible, so semantics must be derived elsewhere; `rx_handler_result_t` implies direct hook into Linux RX handler path.
