# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/rx.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/rx.c`
Purpose: shared Rx buffer/page-pool sizing and packet-type helper logic for Intel Ethernet drivers.

Important symbols/configuration: page-pool sizing helpers `libeth_rx_hw_len_mtu`, `libeth_rx_hw_len_truesize`, `libeth_rx_page_pool_params`, zero-copy variant `libeth_rx_page_pool_params_zc`, queue lifecycle `libeth_rx_fq_create/destroy`, slow recycle `libeth_rx_recycle_slow`, and `libeth_rx_pt_gen_hash_type`.

Dependencies: `page_pool`, XDP page-pool registration, `net/libeth/rx.h`, export infrastructure.

Integration role: reusable queue setup and buffer-dimension logic for drivers using libeth. It centralizes headroom/truesize/HW length policy and one piece of packet-type-to-XDP hash mapping.

Risks: sizing math is subtle and directly affects DMA-sync lengths, page fragmentation, and zerocopy eligibility. `libeth_rx_page_pool_params_zc` only supports certain queue types.

Study notes: the most valuable part is the distinction between hardware writeable length vs buffer truesize; that determines memory efficiency and XDP/zerocopy behavior.
