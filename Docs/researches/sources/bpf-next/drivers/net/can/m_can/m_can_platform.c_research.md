# Research: sources/bpf-next/drivers/net/can/m_can/m_can_platform.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/m_can_platform.c`
Purpose: platform/IOMEM glue for embedded M_CAN instances with separate register and message RAM resources. Important symbols are `struct m_can_plat_priv`, MMIO/FIFO accessors, `m_can_plat_probe()`, runtime PM clock enable/disable handlers, optional PHY handling, and `is_peripheral = false`. Integration role: parses resources/IRQ/clocks/PHY from firmware, then hands a populated `m_can_classdev` to the shared core. Risks are mainly firmware-resource mismatches and shared message-RAM mapping assumptions; study note: this file is the clearest example of the “non-peripheral” execution model used by the core.
