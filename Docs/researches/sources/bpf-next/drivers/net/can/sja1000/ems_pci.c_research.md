# Research: sources/bpf-next/drivers/net/can/sja1000/ems_pci.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/ems_pci.c`
Purpose: PCI/PCIe/PC-104P board driver for EMS cards carrying one or more SJA1000 controllers behind different bridge chips.

Important symbols/configuration:
- `struct ems_pci_card` tracks bridge version, channel count, mapped config/controller BARs, and per-channel netdevs.
- Supports three hardware generations:
  - v1 via Siemens/PITA-2
  - v2 via PLX9030
  - v3 via ASIX AX99100
- Version-specific register accessors and IRQ-post handlers (`*_post_irq`) abstract bridge differences.
- `ems_pci_check_chan()` switches controller to PeliCAN mode to probe presence.

Dependencies:
- PCI core, SJA1000 core registration helpers, MMIO accessors.

Integration role:
- Detects board generation from PCI IDs/vendor.
- Maps bridge/config BARs, performs board reset/signature check, instantiates one SJA1000 netdev per detected channel.
- Uses SJA1000 shared IRQ handling via `IRQF_SHARED`.

Risks:
- Cleanup path mixes registered and unregistered channels; relies on `card->net_dev[]` ownership discipline.
- v1 signature probing is board-specific and rigid.
- Interrupt enable/ack logic is bridge-specific; regressions here would affect all channels.

Study notes:
- This is typical “bus glue” code: minimal CAN logic, mostly mapping/reset/IRQ plumbing.
