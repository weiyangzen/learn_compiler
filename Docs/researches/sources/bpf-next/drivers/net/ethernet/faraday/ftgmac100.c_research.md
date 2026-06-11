# Research: sources/bpf-next/drivers/net/ethernet/faraday/ftgmac100.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/faraday/ftgmac100.c`
- Purpose: full-featured Faraday/Aspeed gigabit MAC driver with DMA descriptor rings, NAPI, PHY/MDIO or fixed-link/NCSI modes, pause/VLAN/checksum offloads, runtime ring resizing, and recovery/reset logic.
- Important symbols/config: queue bounds/defaults (`MIN/MAX/DEF_*_QUEUE_ENTRIES`), RX/TX thresholds, `struct ftgmac100` state, hardware bring-up/reset (`ftgmac100_reset_mac`, `ftgmac100_reset_and_config_mac`, `ftgmac100_init_hw`, `ftgmac100_start_hw`), ring helpers, and the reset work item.
- Dependencies: uses `ftgmac100.h` register/descriptor definitions, DMA API, PHYLIB/fixed PHY, optional NC-SI, device tree, optional MDIO child node, Aspeed clocks/reset controls, and workqueues.
- Integration role: probe chooses SoC variant from DT match data, sets descriptor end-of-ring masks, optionally registers MDIO, connects PHY/NCSI, configures clocks/resets, advertises offload features, and registers the netdev.
- Datapath notes: RX allocates SKBs per descriptor and falls back to a scratch DMA buffer when allocation fails. TX supports SG, checksum offload, and VLAN insertion across descriptor chains. NAPI polls both RX and TX completions and keeps itself alive while TX completions remain pending.
- Reset/recovery notes: the driver has a strong recovery path. AHB errors or TX timeouts schedule `reset_task`, which stops the stack under RTNL/PHY/MDIO locks, resets MAC state, frees DMA mappings, rebuilds rings, and restarts hardware. Ring size changes piggyback on the same reset machinery.
- Risks: locking/order is subtle, especially around `ftgmac100_adjust_link()` temporarily dropping the PHY lock to keep lock ordering compatible with reset. Aspeed-specific branches alter reset sequencing, descriptor EOR bits, clocks, and TM arbitration. Feature toggles and runtime ring resizing only fully apply after reset/restart when the interface is up.
