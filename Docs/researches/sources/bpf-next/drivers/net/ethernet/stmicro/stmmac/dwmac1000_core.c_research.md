# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000_core.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000_core.c`
- Implements the GMAC core callback table `dwmac1000_ops`: core init, interrupt masking, RX checksum enable, MAC address programming, multicast/unicast filtering, flow control, PMT, EEE/LPI, PCS handling, debug counter extraction, loopback, setup, and 1588 auxiliary snapshot/PTP enable flow.
- Integration is dense with generic helpers like `stmmac_integrated_pcs_init()`, `stmmac_set_mac_addr()`, `stmmac_get_ptptime()`, and `ptp_clock_event()`. Risks/study notes: `set_filter()` depends on `dev->base_addr` rather than `hw->pcsr`; extended hash support only covers `mcbitslog2` 6/7/8; PTP AUX snapshot enable waits for `GMAC_PTP_TCR_ATSFC` to clear and returns `-EOPNOTSUPP` for unsupported request types.
