# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.c

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.c`
- Purpose: TC flower offload implementation for BNXT, including flow parsing, hardware capability filtering, HWRM flow/tunnel programming, shared-L2/tunnel handle deduplication, and periodic hardware stats collection.
- Important symbols: `bnxt_tc_setup_flower()`, `bnxt_init_tc()`, `bnxt_shutdown_tc()`, `bnxt_tc_flow_stats_work()`, `bnxt_tc_parse_flow()`, `bnxt_tc_parse_actions()`, `bnxt_hwrm_cfa_flow_alloc()`, `bnxt_hwrm_cfa_flow_free()`, tunnel helpers such as `bnxt_tc_get_encap_handle()` / `bnxt_tc_get_decap_handle()`.
- Dependencies: flower classifier APIs, `flow_dissector`, TC action types, VXLAN/tunnel APIs, route/neighbour lookup for encap/decap header resolution, HWRM CFA commands from the firmware ABI, and VF representor helpers from `bnxt_vfr.h`.
- Integration role: converts kernel TC rules into BNXT firmware flow objects. It supports PF-origin and VF-representor-origin flows by setting `src_fid`, and it shares tunnel/L2 programming across multiple rules via rhashtable-backed caches.
- Hardware/config limits visible here: requires `bp->hwrm_spec_code >= 0x10803`; only chain 0 is accepted; tunnel encap only supports IPv4/VXLAN; partial wildcarding is rejected for MACs, VLAN TPID, and ethertype; L4 port matches require TCP/UDP.
- Risks: many software-side validations intentionally reject rules that Linux TC can express; tunnel resolution depends on current routing/neighbour state and only accepts egress through the PF or PF-backed VLAN device; flow replacement deletes old hardware state before the new allocation is guaranteed to succeed.
- Study notes: understand this file in layers: parse rule/actions into `struct bnxt_tc_flow`, run `bnxt_tc_can_offload()`, allocate shared tunnel/L2 references, then issue `HWRM_CFA_FLOW_ALLOC`. The stats path is a separate batch polling mechanism with wraparound handling.
