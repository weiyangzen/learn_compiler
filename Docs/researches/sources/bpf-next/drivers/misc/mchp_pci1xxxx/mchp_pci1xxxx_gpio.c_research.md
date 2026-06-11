# Research: sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gpio.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gpio.c`
- Purpose: auxiliary GPIO controller/IRQ driver for the PCI1XXXX device, exposing 93 GPIOs with pin config, interrupt routing, and wake support.
- Important symbols/config: large register-offset macro set; `struct pci1xxxx_gpio`; GPIO ops (`direction_input/output`, `get`, `set`, `set_config`); IRQ chip methods; PM hooks `pci1xxxx_gpio_suspend/resume`.
- Dependencies: gpiolib, irqchip helpers, MMIO via BAR region from parent aux data, PCI config reads for device revision.
- Integration role: consumes the auxiliary device created by `mchp_pci1xxxx_gp.c`, maps BAR0, registers a `gpio_chip`, and handles the shared IRQ vector.
- Risks: `pci1xxxx_gpio_set_type()` programs hardware without taking `priv->lock` and uses `handle_edge_irq` even for level-trigger modes; `irq_base` field is unused here; `pdata` NULL-check is redundant because it points to an embedded member.
- Study notes: banked register layout is 32/32/29 pins; suspend programs wake masks and special reset/global-config bits, with an extra reset bit only for `dev_rev >= 0xC0`.
