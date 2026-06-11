# Research: sources/bpf-next/drivers/net/can/sja1000/ems_pcmcia.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/ems_pcmcia.c`
Purpose: PCMCIA board driver for EMS CPC-CARD SJA1000 adapters.

Important symbols/configuration:
- `struct ems_pcmcia_card` stores channel count, mapped base, and per-channel netdevs.
- Commands `EMS_CMD_RESET`, `EMS_CMD_MAP`, `EMS_CMD_UMAP` manage card memory mapping state.
- Custom top-level IRQ handler loops over channels and repeatedly calls `sja1000_interrupt()` until quiescent.

Dependencies:
- PCMCIA core, SJA1000 core, MMIO reads/writes.

Integration role:
- `probe()` configures PCMCIA windows, enables the device, then `ems_pcmcia_add_card()` maps memory, resets/maps the card, detects channels, registers SJA1000 netdevs, and requests shared IRQ.
- Uses `SJA1000_CUSTOM_IRQ_HANDLER` because interrupt dispatch is card-level.

Risks:
- Probe helpers return `0` even on some PCMCIA setup failures after logging, which may hide binding failures.
- Uses legacy `printk()` patterns and minimal structured error reporting.
- Presence check is a fixed `0xAA55` signature.

Study notes:
- Compare with EMS PCI version: the per-channel CAN setup is similar, but IRQ aggregation is handled entirely in this file.
