# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/mac.h

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/mac.h`
Purpose: shared FMan MAC abstraction used by the generic MAC driver and backend implementations. Important symbols: `struct mac_device` with register mapping, port links, phylink state, and MAC-operation function pointers; `PORT_NUM`, `struct dpaa_eth_data`, and helper `fman_config_to_mac()`. Dependencies/integration: front-end for `mac.c`, back-end contract for `fman_tgec.c` and siblings, and carrier for bound `struct fman_port *` objects. Risks/study notes: function-pointer surface is broad and mixes control, stats, multicast, timestamp, and speed-update responsibilities, so backend completeness matters.
