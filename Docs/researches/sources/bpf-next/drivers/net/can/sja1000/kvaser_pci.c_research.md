# Research: sources/bpf-next/drivers/net/can/sja1000/kvaser_pci.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/kvaser_pci.c`
Purpose: PCI driver for Kvaser PCIcan-family boards with up to four SJA1000 channels.

Important symbols/configuration:
- `struct kvaser_pci` combines per-card shared resources with a master/slave channel arrangement.
- Uses AMCC S5920 config registers for interrupt enable and passive-mode setup.
- `number_of_sja1000_chip()` probes present channels by asserting reset and reading `MOD_RM`.

Dependencies:
- PCI core, SJA1000 core, MMIO.

Integration role:
- Maps three BARs: S5920 config, Xilinx board-wide area, and channel register area.
- Adds channel 0 as the master device, then links additional channel netdevs through `slave_dev[]`.
- Removal tears down all channels from the master’s private board structure.

Risks:
- Resource ownership is anchored to channel 0/master; partial probe failures must preserve that invariant.
- Board interrupt enable/disable is not per-channel, so channel teardown ordering matters.

Study notes:
- This file uses a “master netdev owns the board” pattern rather than a separate card object allocation.
