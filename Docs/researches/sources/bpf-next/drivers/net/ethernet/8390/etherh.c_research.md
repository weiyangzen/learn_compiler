# Research: sources/bpf-next/drivers/net/ethernet/8390/etherh.c

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/etherh.c`
Purpose: Acorn expansion-card driver for I-cubed EtherH and ANT EtherM 8390-based NICs.

Important symbols/configuration:
- Private data: `struct etherh_priv`, `struct etherh_data`.
- Media/control helpers: `etherh_setif()`, `etherh_getifstat()`, `etherh_set_config()`, `etherh_reset()`.
- Board DMA hooks: `etherh_block_output`, `etherh_block_input`, `etherh_get_header`.
- Probe/remove: `etherh_probe()`, `etherh_remove()`.
- Card descriptors: `etherm_data`, `etherlan500_data`, `etherlan600_data`, `etherlan600a_data`, `etherh_ids[]`.

Dependencies:
- Acorn ecard APIs, platform-specific MEMC/IOC mappings.
- Private inclusion of `lib8390.c`.

Integration role:
- Maps card resources, configures media-selection GPIO/control semantics, installs card-specific remote-DMA accessors, and uses the 8390 core for Rx/Tx/ring logic.
- Supports automedia by toggling between BNC and TP based on link indication.

Risks:
- Media detection/reset logic overloads `ei_local->interface_num` as a flag, which is subtle shared state.
- IRQ behavior differs between NIC-slot and non-NIC-slot cards.
- Remote DMA helpers are word/byte sensitive and manually handle timeouts.
- MAC parsing from expansion-card chunk strings (`etherh_addr`) is format-fragile.

Study notes:
- This driver is a good example of board-specific control-plane complexity layered on an unchanged 8390 datapath.
- The `etherh_data` tables encode most per-card layout differences.
