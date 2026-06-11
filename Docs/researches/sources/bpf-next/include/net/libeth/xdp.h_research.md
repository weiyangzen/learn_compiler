# Research: sources/bpf-next/include/net/libeth/xdp.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/libeth/xdp.h`
- Purpose: central libeth XDP/XSK helper header for generic Rx, `XDP_TX`, `.ndo_xdp_xmit()`, queue sharing/locking, timer-driven cleanup, buffer lifecycle, and driver boilerplate generation.
- Important symbols: `LIBETH_XDP_{PASS,DROP,ABORTED,TX,REDIRECT}` verdict bits; `struct libeth_xdp_buff` extends `xdp_buff` with `desc` and flexible `priv[]` while preserving layout compatibility with `xdp_buff_xsk`; `struct libeth_xdp_tx_frame`, `struct libeth_xdp_tx_bulk`, `struct libeth_xdpsq`, and `struct libeth_xdp_tx_desc` form the generic Tx abstraction.
- Configuration/layout constraints: heavy use of `static_assert`, alignment macros, and little-endian optimization via `__LIBETH_WORD_ACCESS`; stack-allocation helpers intentionally use `__uninitialized` for hot paths.
- Dependencies: Linux XDP core, BPF tracing, page pool/netmem DMA helpers, `net/libeth/rx.h`, `net/libeth/tx.h`, and AF_XDP pool types.
- Integration role: drivers provide queue prep / descriptor fill / finalize callbacks, then compose standardized Rx and Tx flows through macros like `LIBETH_XDP_DEFINE_FLUSH_TX`, `LIBETH_XDP_DEFINE_RUN`, and `LIBETH_XDP_DEFINE_FINALIZE`.
- Risks: correctness depends on ABI-like struct compatibility with `xdp_buff_xsk`; queue locking is conditional on a static key and per-queue `share` bit, so prep/finalize logic must match; bulk flush failures partially send and trigger exception cleanup; DMA sync/unmap paths differ by frame type and are easy to misuse in driver callbacks.
- Study notes: follow the major execution paths separately: Rx buffer assembly (`libeth_xdp_process_buff`), program execution (`__libeth_xdp_run_prog` / `__libeth_xdp_run_pass`), bulk Tx enqueue/flush (`libeth_xdp_tx_xmit_bulk`), and Tx completion (`__libeth_xdp_complete_tx`). The macro layer is large but mostly wraps these core primitives.
