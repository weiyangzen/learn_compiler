# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_tc.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_tc.c`
- Purpose: hardware traffic-control offload implementation for u32 RX parser rules, L3/L4 flow filters, CBS, TAPRIO/EST/FPE, ETF/TBS, mqprio, and limited receive flow steering.
- Important symbols: `tc_init()`, `tc_setup_cls_u32()`, `tc_setup_cls()`, `tc_setup_cbs()`, `tc_setup_taprio()`, `tc_setup_etf()`, `tc_query_caps()`, and exported op tables `dwmac4_tc_ops` / `dwmac510_tc_ops`.
- RX parser path: `tc_fill_entry()` converts a single u32 key into one or two hardware entries depending on unaligned offset, with `tc_fill_all_pass_entry()` reserving the terminal pass-all rule.
- Flow classification path: `tc_add_flow()` parses basic/IPv4/port dissector keys and configures hardware L3/L4 filters; separate RFS-style helpers map VLAN priority and EthType (`LLDP`, `1588`) to RX traffic classes.
- Time-aware shaping path: `stmmac_calc_tas_basetime()` normalizes base time into the future; `tc_taprio_configure()` programs EST gate control list, base/cycle times, max SDU mapping, and FPE preemptible class mapping.
- Dependencies: net/sched offload APIs, `dwmac4.h`/`dwmac5.h`, hardware helpers such as `stmmac_rxp_config()`, `stmmac_config_l3_filter()`, `stmmac_config_cbs()`, `stmmac_est_configure()`, and many `priv->dma_cap` feature bits.
- Risks: many paths partially mutate software state before hardware programming succeeds; most have cleanup, but failure ordering matters. Flow offload is disabled when RSS is enabled, and some filters support only full masks or a very small number of entries.
- Study notes: `dwmac510_tc_ops` adds real mqprio/FPE-aware taprio support; `dwmac4_tc_ops` rejects those combinations via extack. CBS queue 0 is intentionally excluded because it is not AVB-capable.
