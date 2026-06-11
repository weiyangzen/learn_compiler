# Research: sources/bpf-next/drivers/gpio/gpio-pch.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pch.c`
PCI GPIO/IRQ driver for Intel EG20T and ROHM/LAPIS ML7223 variants, built around the MMIO `struct pch_regs` layout and a per-device `struct pch_gpio` holding saved suspend state and a dynamically allocated IRQ base. Probe maps BAR1, registers the gpiochip, allocates per-line IRQ descriptors, masks/enables the controller IRQ block, installs a shared parent IRQ, and uses the generic-IRQ-chip framework for per-line `ack/mask/unmask/set_type`. Integration is solid for PCI-era GPIO hardware, but study notes include the device-type-dependent pin count and register save/restore, plus two visible risks: `to_irq()` still returns `irq_base + offset` even if IRQ allocation failed and `irq_base` was set to `-1`, and `pch_irq_type()` only explicitly switches to `handle_edge_irq` for `IRQ_TYPE_EDGE_BOTH`, leaving single-edge cases to prior/default handler state.
