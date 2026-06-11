# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac5.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac5.c`
- Adds 5.xx-only features on top of DWMAC4: automotive safety/ECC/parity/timeout configuration and reporting, RX parser table programming (`dwmac5_rxp_config()`), and flexible PPS output scheduling (`dwmac5_flex_pps_config()`).
- Integration points are consumed from `dwmac410_ops`/`dwmac510_ops`; safety code maps hardware bits to `stmmac_safety_stats`, and RX parser programming temporarily disables RX and the parser while writing table entries through indirect access registers. Risks/study notes: safety-stat dumping depends on struct field layout via `offsetof`; RX parser ordering logic is priority-based and fragment-aware, so malformed entry graphs would be hard to debug.
