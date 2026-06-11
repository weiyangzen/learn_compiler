# Research: sources/bpf-next/include/linux/mfd/rohm-bd957x.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd957x.h`
Provides BD957x/BD9576 regulator IDs, main/sub-IRQ register definitions, voltage tuning register/mask constants, and watchdog/power-trigger register addresses. The long comment explains a nontrivial IRQ model: only main IRQ bits are exposed generically, while sub-drivers must inspect sub-status registers and may temporarily disable IRQs to avoid level-triggered interrupt storms (`IRQS_SILENT_MS`). Study note: this file encodes policy as much as register layout; consumers must understand the IRQ semantics, not just the addresses.
