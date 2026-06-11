# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.c`
- Purpose: minimal XDP/AF_XDP integration for stmmac, covering XSK pool setup/teardown and BPF program attach/detach.
- Important symbols: `stmmac_xdp_setup_pool()`, `stmmac_xdp_enable_pool()`, `stmmac_xdp_disable_pool()`, and `stmmac_xdp_set_prog()`.
- Dependencies: XDP socket driver APIs, queue/channel/NAPI helpers from the driver core, DMA mapping helpers, and XDP open/release helpers not shown here (`stmmac_xdp_open()`, `stmmac_xdp_release()`, `stmmac_xsk_wakeup()`).
- Integration role: enables zero-copy on a queue pair by DMA-mapping the XSK pool, switching that queue from separate RX/TX NAPI to combined `rxtx_napi`, and marking the queue bit in `af_xdp_zc_qps`.
- Risks: enabling/disabling a pool reconfigures queue/NAPI state live; ordering errors would be disruptive. XDP is rejected for jumbo MTUs, and RX SPH is forcibly disabled while XDP is active.
- Study notes: buffer-size check explicitly requires room for double-tagged Ethernet frames, reflecting the driver’s VLAN expectations even in zero-copy mode.
