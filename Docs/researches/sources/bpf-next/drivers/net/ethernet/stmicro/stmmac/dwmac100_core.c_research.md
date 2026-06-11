# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100_core.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100_core.c`
- Minimal 10/100 MAC core backend `dwmac100_ops`: init, register dump, MAC address read/write, multicast hash filtering, simple flow control, loopback, and `dwmac100_setup()` link/MII description.
- Integration with generic stmmac is intentionally sparse: no RX IPC, no PMT, no IRQ-status decoding, and `set_umac_addr()` ignores `reg_n` because this generation only exposes the base address slot. Study note: this is the simplest reference point for legacy STMMAC behavior.
