# Research: sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-rx.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-rx.c`
Purpose: Rockchip RX path, including FIFO decode, CAN/CAN-FD frame reconstruction, RX offload queueing, and self-reception-based TX completion/erratum handling.

Important symbols/configuration:
- `rkcanfd_fifo_header_to_cfd_header()` converts FIFO metadata into a `canfd_frame`.
- `rkcanfd_rxstx_filter()` detects self-received TX frames and uses them to complete TX or detect erratum 6 (extended frame mangled into standard frame).
- `rkcanfd_fifo_header_empty()` implements erratum 5 empty-FIFO detection heuristic.
- `rkcanfd_handle_rx_int()` drains the RX FIFO until `RX_FIFO_CNT` reaches zero.

Dependencies:
- Shared TX helpers (`rkcanfd_handle_tx_done_one()`, `rkcanfd_xmit_retry()`), shared timestamping, CAN RX offload.
- `memcmp`, netdev queue helpers, echo skb ring.

Integration role:
- Called from the core IRQ handler on `RX_FINISH_INT`.
- Queues data and error frames with hardware timestamps into RX offload rather than direct `netif_receive_skb()`.

Risks:
- The RX path doubles as TX completion for erratum 6 systems; disabling self-reception semantics would break correctness.
- Raw data is read into stack `canfd_frame` storage before skb allocation; header/data decoding must stay consistent with hardware layout.
- Standard-mode operation explicitly drops CAN-FD frames if FD mode is not enabled.

Study notes:
- The most hardware-specific logic lives here, especially the workarounds.
- Compare `rkcanfd_can_frame_header_equal()` and `_data_equal()` with TX formatting in `-tx.c`.
