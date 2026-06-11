# Research: sources/bpf-next/drivers/char/ipmi/Kconfig

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/Kconfig`
Build-time configuration for the IPMI subtree, centered on `IPMI_HANDLER` and then branching into host-side transports (`IPMI_SI`, `IPMI_SSIF`, `IPMI_IPMB`, `IPMI_POWERNV`), user-visible interfaces (`IPMI_DEVICE_INTERFACE`, `IPMB_DEVICE_INTERFACE`), watchdog/power controls, and BMC-side controllers (`ASPEED_*`, `NPCM7XX_*`, `SSIF_IPMI_BMC`). The file also captures dependency wiring such as `I2C`, `I2C_SLAVE`, `REGMAP_MMIO`, `MFD_LS2K_BMC_CORE`, and the KUnit test gate for SSIF BMC. Study note: this is the top-level integration map for which source files can build at all.
