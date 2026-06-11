# Research: sources/bpf-next/drivers/net/ethernet/renesas/rtsn.c

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rtsn.c`
- Purpose: single-netdev Renesas Ethernet-TSN driver for `renesas,r8a779g0-ethertsn`, covering DMA ring setup, mode transitions, MAC/PHY management, timestamping, and runtime datapath.
- Important symbols/configuration: `struct rtsn_private` is the whole device state; `rtsn_desc_alloc()`/`rtsn_chain_init()`/`rtsn_chain_format()` prepare BAT tables and TX/RX rings; `rtsn_hw_init()` drives RESET -> CONFIG -> OPERATION; `rtsn_open()/rtsn_stop()/rtsn_start_xmit()/rtsn_poll()` are the netdev datapath; `rtsn_mdio_alloc()` temporarily forces CONFIG mode to register MDIO access.
- Dependencies: uses `rtsn.h` for register and descriptor ABI, `rcar_gen4_ptp.h` for PHC/timestamps, plus Linux DMA, phylib, OF MDIO, reset controller, NAPI, and runtime PM.
- Integration role: probe maps `"tsnes"` and `"gptp"` resources, allocates/registers one Ethernet device, registers PHC and MDIO, then open-time init allocates rings, resets/configures hardware, connects PHY, and requests separate TX/RX IRQs.
- Risks: TX path only accepts frames fitting a single descriptor (`skb->len < TX_DS`), unlike `rswitch`; timestamp TX completion uses current PHC time in `rtsn_tx_free()` rather than a hardware-returned per-packet timestamp; RX refill stops on allocation failure and leaves progress for later NAPI runs.
- Study notes: the mode-machine helpers (`rtsn_read_mode()`, `rtsn_wait_mode()`, `rtsn_change_mode()`) are central because link changes and MDIO registration both rely on explicit DISABLE/CONFIG transitions.
