# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/Kconfig

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/Kconfig`
- Purpose: Kconfig for the OKI/Intel EG20T-compatible PCI GbE driver.
- Important symbols/configuration: `CONFIG_PCH_GBE` is `tristate`; depends on `PCI`, `PTP_1588_CLOCK`, and architecture constraints `(MIPS_GENERIC || X86_32 || COMPILE_TEST)`; selects `MII`, `PTP_1588_CLOCK_PCH`, and `NET_PTP_CLASSIFY`.
- Integration role: ties the driver to PTP timestamp support and legacy MII helpers, indicating the implementation exposes both ordinary Ethernet and PTP hardware timestamp features.
- Risks: architecture dependency is narrow; enabling under unsupported runtime platforms would rely on `COMPILE_TEST` only.
- Study notes: the help text shows the driver is shared across Intel EG20T PCH and OKI/ROHM companion chips with compatible MAC blocks.
