# Research: sources/bpf-next/drivers/net/can/m_can/Kconfig

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/Kconfig`
Purpose: Kconfig menu for Bosch M_CAN core and its PCI, platform, and TI TCAN4x5x transports. Important configuration edges: `CAN_M_CAN` selects `CAN_RX_OFFLOAD`, TCAN depends on SPI and selects `REGMAP_SPI`, while PCI/platform variants depend on `PCI` and `HAS_IOMEM`. Integration role: defines the build-time split between generic controller logic and bus-specific glue. Risk/study note: transport capability differences matter later in the code, especially IRQ vs polling and peripheral offload behavior.
