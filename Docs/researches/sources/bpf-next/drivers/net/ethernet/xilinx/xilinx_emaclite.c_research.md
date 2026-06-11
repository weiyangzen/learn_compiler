# Research: sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_emaclite.c

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_emaclite.c`
- Purpose/integration: simple Xilinx EmacLite driver for the lightweight MAC core; uses memory-mapped ping-pong TX/RX buffers instead of DMA rings, optional internal MDIO bus, and classic interrupt-driven RX/TX completion without NAPI.
- Important symbols/config: buffer/register layout (`XEL_*`), `struct net_local`, aligned copy helpers for 16/32-bit buffer format conversion, `xemaclite_send_data()`/`xemaclite_recv_data()`, and DT properties `xlnx,tx-ping-pong`, `xlnx,rx-ping-pong`, `phy-handle`.
- Dependencies/study notes: integrates with PHYLIB via `of_phy_connect()`, ethtool link settings via generic PHY helpers, and OF resource/clock helpers; MDIO registration is conditional and also detects when another EmacLite instance already owns the shared MDIO block.
- Risks: only one deferred TX skb is buffered, so throughput/backpressure behavior is intentionally minimal; `get_bool()` expects a 32-bit property payload rather than pure DT boolean presence; MAC address setter does not do its own validation beyond net core expectations.
