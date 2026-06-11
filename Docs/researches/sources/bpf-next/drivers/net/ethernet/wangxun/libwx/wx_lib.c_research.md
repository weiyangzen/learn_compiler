# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_lib.c

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_lib.c`
Purpose: shared datapath/runtime library: RX/TX fast paths, NAPI polling, DIM/adaptive interrupt moderation, interrupt/vector scheme setup, queue/ring resource management, feature negotiation, and service work scheduling.

Important symbols/configuration:
- Packet decode/receive path: `wx_ptype_lookup`, `wx_decode_ptype`, `wx_clean_rx_irq`, `wx_process_skb_fields`, checksum/VLAN/hash/RSC helpers.
- Transmit path: `wx_xmit_frame`, `wx_xmit_frame_ring`, `wx_tso`, `wx_tx_csum`, `wx_tx_map`, `wx_tx_ctxtdesc`.
- NAPI/interrupts: `wx_poll`, `wx_msix_clean_rings`, `wx_write_eitr`, `wx_configure_vectors`, `wx_init_interrupt_scheme`, `wx_clear_interrupt_scheme`.
- Resource management: `wx_setup_resources`, `wx_free_resources`, per-ring setup/free/clean helpers, page-pool setup, head write-back support.
- Feature plumbing: `wx_get_stats64`, `wx_set_features`, `wx_fix_features`, `wx_features_check`, `wx_set_ring`, service timer/work helpers.

Dependencies:
- Calls into `wx_hw.c` for hardware toggles and stats (`wx_intr_enable`, `wx_update_stats`, `wx_enable_rss`, etc.).
- Calls PTP RX/TX helpers from `wx_ptp.h`.
- Uses Linux networking subsystems extensively: NAPI, GRO, page_pool, DIM, checksum/GSO/VLAN helpers, PCI IRQ allocation.

Integration role:
- This is the shared data-plane engine beneath per-device netdev ops.
- It turns configured `struct wx_ring`/`struct wx_q_vector`/hardware registers into working RX/TX queues and interrupt handling.
- It also mediates feature changes from the netdev layer back into hardware resets or reconfiguration.

Risks:
- Fast-path correctness depends on subtle descriptor semantics, DMA sync ordering, and ring index bookkeeping.
- `wx_alloc_q_vector` appears to invert the default-ITR selection expression (`wx->tx_itr_setting ? default_itr : wx->tx_itr_setting` and same for RX), which reads like a likely bug or at least surprising logic.
- Error unwinding in TX mapping and ring resize is manual and easy to get wrong.
- Feature setters can trigger resets or partial live reconfiguration depending on flag combinations; order matters.

Study notes:
- Read RX path first (`wx_clean_rx_irq`) and TX path second (`wx_xmit_frame_ring`) to understand steady-state dataplane behavior.
- Interrupt scheme setup (`wx_set_num_queues` -> MSI-X acquisition -> q_vector allocation -> ring caching) explains how software queues map onto hardware indices.
- `wx_fix_features` documents an explicit policy: 802.1Q and 802.1ad stripping/insertion/filtering must be toggled in pairs.
