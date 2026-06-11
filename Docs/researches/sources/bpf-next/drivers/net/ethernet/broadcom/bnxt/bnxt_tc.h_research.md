# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.h

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.h`
- Purpose: type definitions and public entry points for BNXT flower offload.
- Important symbols: `struct bnxt_tc_l2_key`, `bnxt_tc_l3_key`, `bnxt_tc_l4_key`, `bnxt_tc_actions`, `bnxt_tc_flow`, `bnxt_tc_tunnel_node`, `bnxt_tc_l2_node`, `bnxt_tc_flow_node`; action and flow flag bitfields; `bnxt_tc_flower_enabled()` inline.
- Configuration gates: real definitions exist only under `CONFIG_BNXT_FLOWER_OFFLOAD`; otherwise the header exports no-op or `-EOPNOTSUPP` stubs.
- Dependencies: uses core networking types such as `struct ip_tunnel_key`, flow offload command types, and driver-owned `bnxt_tc_flow_stats`.
- Integration role: establishes the in-memory schema that `bnxt_tc.c` uses for rule parsing, HWRM programming, and cache bookkeeping. The fixed `BNXT_TC_L2_KEY_LEN` is especially relevant to the shared-L2 rhashtable keys.
- Risks: the `bnxt_eth_addr_key_mask_invalid` macro depends on local helper functions like `is_wildcard()` existing in the `.c` compilation unit; the compact L2 key length means only the first 16 bytes of the struct participate in hash keying.
- Study notes: the header makes clear that offload caching is split across three domains: flow cookie table, shared L2 table, and shared tunnel tables.
