# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.h

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.h`
- Purpose: DCB data model and shared constants for the ixgbe driver.
- Important symbols/configuration: sizes (`MAX_TRAFFIC_CLASS`, `MAX_USER_PRIORITY`, `MAX_BW_GROUP`), error codes, `enum strict_prio_type`, `enum dcb_pfc_type`, core structs (`tc_bw_alloc`, `tc_configuration`, `ixgbe_dcb_config`), and credit constants such as `DCB_CREDIT_QUANTUM`, `MAX_CREDIT_REFILL`, `MINIMUM_CREDIT_FOR_TSO`.
- Dependencies: Linux `dcbnl.h` for IEEE types and DCB userspace/kernel interface constants; `ixgbe_type.h` for hardware context types.
- Integration role: shared schema linking DCB netlink handling, generic DCB logic, and per-generation register programming.
- Risks: the same `tc_configuration.path[2]` array is reused for TX and RX via `DCB_TX_CONFIG`/`DCB_RX_CONFIG`; callers must preserve that convention. Credit-related constants encode hardware limits, so any mismatch in future hardware support would need structural updates here first.
- Study notes: read this before `ixgbe_dcb.c`; it explains the meaning of “BWG”, “link_percent”, refill vs max credits, and why the code can support both grouped CEE bandwidth and IEEE ETS.
