# Research: sources/bpf-next/drivers/net/can/sja1000/peak_pci.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/peak_pci.c`
Purpose: PCI/PCIe/miniPCI/cPCI/ExpressCard driver for PEAK-System SJA1000 boards, including optional ExpressCard LED control over a GPIO-bitbanged I2C bus.

Important symbols/configuration:
- `struct peak_pci_chan` stores per-channel config base, interrupt ack mask, previous device link, and optional ExpressCard LED card pointer.
- `peak_pci_icr_masks[]` maps channel number to PITA interrupt status bits.
- PCI ID table covers multiple PEAK product variants; `driver_data` carries product name.
- ExpressCard-only support under `CONFIG_CAN_PEAK_PCIEC` adds:
  - `struct peak_pciec_card`
  - GPIO/I2C emulation over PITA
  - PCA9553 LED driver and delayed work
  - overloaded `write_reg` to drive LEDs from controller mode transitions.

Dependencies:
- PCI core, SJA1000 core, optionally I2C/i2c-algo-bit.

Integration role:
- Determines channel count from subsystem ID, maps common/config BARs, toggles reset/mux GPIO, allocates one SJA1000 netdev per channel, links them as a reverse chain through `prev_dev`, then enables interrupts.
- Optional ExpressCard path initializes LEDs before `register_sja1000dev()`.

Risks:
- Complex cleanup across chained devices and optional ExpressCard shared resources.
- Interrupt ack is fast-path optimized via cached `icr_mask`; incorrect mask breaks only specific channels.
- LED-control hook overloads register writes to `SJA1000_MOD`; any alternate mode transitions may bypass intended LED behavior.

Study notes:
- Separate the generic PEAK PCI path from the ExpressCard block; the latter is a substantial side subsystem.
