# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_txrx_common.h

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_txrx_common.h`
- Purpose: shared TX/RX/XDP/AF_XDP function declarations and small constants for common datapath code.
- Important symbols: XDP result bits `IXGBE_XDP_*`; transmit command macro `IXGBE_TXD_CMD`; prototypes for RX cleanup and skb processing, XDP TX and redirect support, queue rearm, ring enable/disable, AF_XDP pool setup/wakeup, zero-copy RX cleanup, and per-ring stats updates.
- Dependencies/config: references `ixgbe_ring`, `ixgbe_q_vector`, `xdp_frame`, `xsk_buff_pool`, `net_device`, and advanced RX descriptor types defined elsewhere.
- Integration role: this header is the narrow interface between common datapath helpers and their implementations in source files not shown here. It groups classic skb path, XDP fast path, and AF_XDP zero-copy support.
- Risks: the XDP return flags are bitwise state, not a simple enum; callers must combine/test them correctly. `IXGBE_TXD_CMD` hard-codes `EOP|RS`, so users rely on additional per-packet flags elsewhere.
- Study notes: this file is an API surface, not logic. Use it to map the datapath subsystems present in the driver: standard RX/TX, XDP, zero-copy sockets, and queue control.
