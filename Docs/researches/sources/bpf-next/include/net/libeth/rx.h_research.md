# Research: sources/bpf-next/include/net/libeth/rx.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/libeth/rx.h`
Shared libeth receive-path abstractions: buffer/headroom sizing constants, fill-queue buffer structs (`libeth_fqe`, `libeth_fq`), allocation/recycle/sync helpers, decoded packet-type enums/struct (`libeth_rx_pt`), checksum metadata (`libeth_rx_csum`), and descriptor info (`libeth_rqe_info`). Dependencies include page-pool, XDP, VLAN, skb constants, and optional IPv6 via packet-type interpretation; integration role is reusable NIC-driver RX plumbing for buffer management plus O(1) interpretation of hardware packet metadata. Risks are around DMA/page-pool lifecycle, headroom/truesize math, feature-gated metadata use (`NETIF_F_RXCSUM`, `NETIF_F_RXHASH`), and hardware/software packet-type mapping; study buffer sizing macros and the packet-type/checksum contract before using it in a driver.
