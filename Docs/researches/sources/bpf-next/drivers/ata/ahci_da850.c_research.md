# Research: sources/bpf-next/drivers/ata/ahci_da850.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_da850.c`
- Purpose: TI DaVinci DA850 platform glue with PHY setup, REFCLK-derived multiplier calculation, and reset workarounds for direct-attached disks and unstable hard reset.
- Important symbols/config: `ahci_da850_calculate_mpy()` converts the external reference clock to PHY `MPY` encoding. `da850_sata_init()` writes the PHY control register. Custom reset ops are `ahci_da850_softreset()` and `ahci_da850_hardreset()`.
- Dependencies/integration: reuses `ahci_platform_ops` with reset overrides. Requires two clocks (`fck`, `refclk`) and a second MMIO resource for a powerdown register. Generic host activation is still done by `ahci_platform_init_host()`.
- Risks/quirks: hard reset may require up to `HARDRESET_RETRIES` due to SoC clocking instability; PMP-enabled softreset can break direct-attached disks and falls back to `pmp=0`. MPY calculation assumes specific refclk divisibility and a fixed 1.5 GHz PLL target.
- Study notes: the core of the file is not AHCI logic but board-specific PHY math and libata reset policy overrides.
