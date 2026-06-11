# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.h`
- Purpose: minimal public wrapper for tc u32 offload.
- Important symbols: `can_tc_u32_offload()` gates offload on `NETIF_F_HW_TC` and initialized `adap->tc_u32`; prototypes for config/delete/init/cleanup.
- Dependencies: `net/pkt_cls.h`, `netdev2adap()`, `struct cxgb4_tc_u32_table`.
- Integration role: exported interface for the main driver tc setup path.
- Risks: capability check is simple and does not encode finer hardware restrictions.
- Study notes: this header is intentionally thin; the real behavior lives in the parser header and `.c`.
