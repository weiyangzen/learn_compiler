# Research: sources/bpf-next/drivers/net/ethernet/sfc/mae.c

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mae.c`
Large EF100 Match-Action Engine control plane implementation covering mport allocation/enumeration, counter-stream control, table-descriptor discovery, match-capability validation, conntrack table access, encapsulation metadata, pedit MAC handles, action set/list allocation, and Action Rule/Outer Rule insertion/update/delete via MCDI. Important clusters are `efx_mae_*mport*`, `efx_mae_start/stop_counters`, table hooks for `TABLE_ID_CONNTRACK_TABLE`, mask classification (`classify_mask`, `efx_mae_match_check_cap_typ`), `efx_mae_allocate_*` resource functions, and rule encoders like `efx_mae_populate_match_criteria`. Dependencies are heavy: MCDI protocol headers/macros, rhashtable, TC/conntrack/encap types, and EF100 NIC-private state. Risks are firmware-contract sensitive: many paths assume exact `outlen`, specific ID-bit semantics for AS vs ASL, only scheme-0 table fields are supported, and `efx_mae_register_encap_match()` visibly writes `ENC_L4_DPORT` twice where the second write appears intended for source-port handling, making that routine worth extra scrutiny.
