# Research: sources/bpf-next/include/net/libeth/xsk.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/libeth/xsk.h`
- Purpose: AF_XDP-specific layer built on top of `libeth/xdp.h`, covering XSK-backed `XDP_TX`, XSK Tx metadata offload, zero-copy Rx processing, fill-queue refilling, and wakeup handling.
- Important symbols: `libeth_xsk_tx_queue_bulk`, `libeth_xsk_tx_fill_buf`, `libeth_xsk_xmit_do_bulk`, `libeth_xsk_process_buff`, and `struct libeth_xskfq`; `libeth_xsktmo` is a sentinel used to select the minimal checksum-offload metadata ops path.
- Configuration: guarded `static_assert` ties `XDP_TXMD_FLAGS_VALID` to `LIBETH_XDP_TX_XSKMD`; metadata support is compile-time and runtime mixed, with a fast path when no metadata ops are present.
- Dependencies: `net/xdp_sock_drv.h`, AF_XDP DMA helpers, XSK pool descriptor APIs, and all generic libeth XDP abstractions from `xdp.h`.
- Integration role: lets NIC drivers share the generic descriptor submission path while swapping in XSK-specific queueing, DMA syncing, metadata, and zero-copy skb construction through `LIBETH_XSK_DEFINE_*` macros.
- Risks: frag chaining relies on `xsk_buff_get_frag()` and container casts; bulk flush failure paths must free XSK buffers correctly; `libeth_xsk_xmit_do_bulk` assumes queue lock/cleanup already happened and that `prep` returns `U32_MAX`, so driver contract violations will silently corrupt behavior.
- Study notes: compare the XSK helpers directly against the non-XSK equivalents in `xdp.h`; most differences are buffer ownership, zero-copy skb creation, and metadata/DMA handling rather than overall control flow.
