# Research: sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-tx.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-tx.c`
Purpose: Rockchip TX formatting, queue management, retry handling, and TX completion accounting.

Important symbols/configuration:
- `rkcanfd_get_effective_tx_free()` returns zero when erratum 6 plus pending extended frame requires conservative queue blocking.
- `rkcanfd_start_xmit_write_cmd()` wraps command writes with erratum 12 workaround.
- `rkcanfd_start_xmit()` formats CAN/CAN-FD frame info and writes payload into TX registers.
- `rkcanfd_handle_tx_done_one()` performs timestamped echo completion and decrements corrected software TX error counter.

Dependencies:
- Shared header queue helpers, offload echo timestamp retrieval, netdev subqueue helpers.

Integration role:
- Registered as `.ndo_start_xmit`.
- Cooperates with RX self-reception filtering for some completion cases.

Risks:
- Uses direct `*(u32 *)(cfd->data + i)` writes; alignment assumptions rely on frame layout and architecture tolerance.
- Queue free-space logic is intentionally distorted by erratum 6 to avoid corruption, affecting throughput.

Study notes:
- Read together with RX erratum handling; neither side is fully understandable in isolation.
