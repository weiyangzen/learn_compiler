# Research: sources/bpf-next/drivers/ssb/driver_gpio.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_gpio.c`
- Purpose: GPIO provider for SSB systems, with implementations for both ChipCommon and EXTIF-backed GPIO blocks and optional IRQ-domain support.
- Important symbols: `ssb_gpio_init/unregister`, ChipCommon and EXTIF `gpio_chip` callbacks, and embedded-only IRQ-domain helpers such as `ssb_gpio_irq_chipco_domain_init` and `ssb_gpio_irq_extif_domain_init`.
- Configuration role: `CONFIG_SSB_DRIVER_GPIO` builds the driver; IRQ support depends on `CONFIG_SSB_EMBEDDED`; EXTIF support depends on `CONFIG_SSB_DRIVER_EXTIF`.
- Dependencies/integration: uses exported GPIO register helpers from chipcommon/extif drivers, Linux gpiolib, irqdomain APIs, and `ssb_mips_irq` for backing interrupt lines.
- Risks: IRQ support only works for SoC-style `SSB_BUSTYPE_SSB`; other buses return `-EINVAL` from `to_irq`. Both ChipCommon and EXTIF handlers use edge emulation by flipping polarity after each interrupt, so missed transitions are a possible hardware-sensitive concern.
- Study notes: the file is structurally split into shared glue, ChipCommon backend, EXTIF backend, then top-level selection in `ssb_gpio_init()`.
