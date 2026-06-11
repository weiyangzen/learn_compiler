# Research: sources/bpf-next/drivers/ata/ahci_dm816.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_dm816.c`
- Purpose: TI DM816 platform glue that initializes the SATA PHY from reference clock data and applies a PMP-related softreset workaround.
- Important symbols/config: `pll_mpy_table[]` plus `ahci_dm816_get_mpy_bits()` derive PHY multiplier encoding. `ahci_dm816_phy_init()` programs two PHY control registers, enabling PLL only on port 0. `ahci_dm816_softreset()` retries with `pmp=0` on direct-attach failure.
- Dependencies/integration: uses generic `ahci_platform_get_resources()`, `ahci_platform_enable_resources()`, and `ahci_platform_init_host()`. Depends on platform-provided clocks already stored into `hpriv`.
- Risks/quirks: assumes two clocks and refclk divisibility by 100; otherwise probe fails. Only softreset is customized, so platform correctness hinges on PHY programming succeeding.
- Study notes: this file is a smaller sibling of `ahci_da850.c`; compare both to see how TI reused the same PMP workaround with different PHY encodings.
