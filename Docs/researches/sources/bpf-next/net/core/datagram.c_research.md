# Research: sources/bpf-next/net/core/datagram.c

Source group: `group-004046-aa37d48c1d9d`
Grouped report: `Docs/researches/groups/group-004046-aa37d48c1d9d_research.md`

## `sources/bpf-next/net/core/datagram.c`
- Purpose: shared networking-core helpers for datagram-style receive, polling, skb-to-user copying, checksum/csum-copy flows, and zerocopy population from iterators.
- Important symbols/configuration:
  - Queue receive/wait path:
    - `connection_based()` treats `SOCK_SEQPACKET` and `SOCK_STREAM` specially.
    - `__skb_wait_for_more_packets()` implements blocking wait with shutdown/error/state/signal handling.
    - `__skb_try_recv_from_queue()` and `__skb_try_recv_datagram()` handle queue traversal, `MSG_PEEK`, offsets, and busy-poll retry.
    - `__skb_recv_datagram()` / `skb_recv_datagram()` provide the public receive helpers.
  - Packet lifetime:
    - `skb_set_peeked()` clones shared skb before mutating `peeked`.
    - `skb_free_datagram()`, `__sk_queue_drop_skb()`, `skb_kill_datagram()` release or forcibly drop received skb.
  - Copy helpers:
    - `__skb_datagram_iter()` is the core iterator over skb linear data, page frags, and frag-list skbs.
    - `skb_copy_datagram_iter()`, `skb_copy_datagram_from_iter()`, `_full()` are the main import/export routines.
    - `skb_copy_and_crc32c_datagram_iter()` exists under `CONFIG_NET_CRC32C`.
    - `skb_copy_and_csum_datagram_msg()` combines copy with checksum validation/update.
  - Zerocopy:
    - `zerocopy_fill_skb_from_iter()` pins user pages into skb frags.
    - `zerocopy_fill_skb_from_devmem()` uses `net_devmem_dmabuf_binding` and only supports `ITER_IOVEC`/`ITER_UBUF`.
    - `__zerocopy_sg_from_iter()` updates skb/socket memory accounting after fragment population.
  - Polling:
    - `datagram_poll_queue()` is the generic poll implementation over an arbitrary receive queue.
    - `datagram_poll()` applies it to `sk->sk_receive_queue`.
- Dependencies:
  - Core skb/socket APIs, queue locking, busy-poll, iov_iter, checksum helpers, page/frag iteration, and optional CRC32C support.
  - Includes local `"devmem.h"` for device-memory backed zerocopy path.
- Integration role:
  - Shared receive/poll/copy substrate for multiple protocols; comments explicitly call out UDP, RAW, PACKET, DDP, IPX, AX.25, and NetROM for shared behavior.
  - Centralizes tricky `MSG_PEEK` semantics and fragmented skb traversal so protocol implementations do not duplicate them.
  - Provides the generic userspace-copy and zerocopy building blocks used below protocol-specific layers.
- Risks:
  - Queue handling mixes lockless checks with explicit queue locks; correctness depends on the exact peek/drop protocol.
  - `MSG_PEEK` on shared skb requires clone-before-mark; mistakes here would corrupt shared buffers.
  - `__skb_datagram_iter()` must revert iterator state on partial traversal and treats unreadable frags or bogus skb layout as faults.
  - Zerocopy paths can hit `MAX_SKB_FRAGS`, page-ref batching subtleties, and different memory accounting rules for stream vs non-stream sockets.
  - Devmem zerocopy is constrained to specific iterator types and binding lookups; unsupported iter types fail early.
- Study notes:
  - Best reading order: receive path, then generic copy iterator, then zerocopy, then poll.
  - `__skb_datagram_iter()` is the main complexity center; it unifies linear head, paged frags, and nested frag-list traversal.
  - When debugging recv behavior, track `MSG_PEEK`, `off`, `last`, and whether the caller expects blocking vs busy-poll retry.
