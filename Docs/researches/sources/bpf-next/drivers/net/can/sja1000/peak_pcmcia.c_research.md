# Research: sources/bpf-next/drivers/net/can/sja1000/peak_pcmcia.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/peak_pcmcia.c`
Purpose: PCMCIA driver for PEAK-System PCAN-PC cards with per-channel LEDs and EEPROM-controlled CAN connector power.

Important symbols/configuration:
- `struct pcan_pccard` owns channel list, cached `ccr`, firmware version, mapped IO, and a LED timer.
- Common-area registers (`PCC_CCR`, `PCC_CSR`, SPI registers, FW version registers) are card-specific.
- LED states are encoded inside `CCR`; `pcan_write_canreg()` hooks mode writes to adjust LED state.
- EEPROM SPI helper `pcan_write_eeprom()` is used to switch CAN connector power on/off.

Dependencies:
- PCMCIA core, SJA1000 core, timer API, IO-mapped register access.

Integration role:
- `probe()` configures IO resources, maps port space, reads FW version, detects channels, registers SJA1000 netdevs, starts LED timer infrastructure, requests shared IRQ, and powers connectors.
- Uses card-level ISR that loops over channels and calls `sja1000_interrupt()`.

Risks:
- EEPROM writes are synchronous/polled and can fail, leaving connector power state inconsistent.
- Presence checking during ISR depends on firmware version registers staying readable.
- Probe continues after `pcan_add_channels(card)` without checking its returned `err`; success is inferred only from `chan_count`.

Study notes:
- This is another board-management-heavy wrapper; CAN logic is almost entirely delegated to `sja1000`.
