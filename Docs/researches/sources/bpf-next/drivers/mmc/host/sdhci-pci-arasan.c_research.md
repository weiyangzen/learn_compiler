# Research: sources/bpf-next/drivers/mmc/host/sdhci-pci-arasan.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-arasan.c`
Purpose: PCI fixup module for an Arasan SD/MMC controller with an integrated PHY, layered onto the generic `sdhci-pci` infrastructure.

Important symbols/configuration:
- Extra host registers `PHY_ADDR_REG`/`PHY_DAT_REG` expose a sideband PHY access protocol using `PHY_WRITE` and `PHY_BUSY`.
- `struct arasan_host` only caches the last changed clock (`chg_clk`) to avoid redundant PHY reprogramming.
- `arasan_phy_init()` calibrates pads and enables CMD/DATA/STRB/CLOCK paths; `arasan_phy_set()` switches PHY mode, tap delays, drive type, DLL trim, and clock frequency selection.
- `arasan_select_phy_clock()` maps MMC timing/clock/enhanced-strobe state to specific PHY settings.
- The exported `sdhci_arasan` fixup object supplies `probe_slot`, custom ops, and private storage for the PCI core to consume.

Dependencies/integration:
- Depends entirely on `sdhci-pci` and generic `sdhci` infrastructure; no standalone probe/driver here.
- The custom `set_clock` first lets SDHCI program the clock, then updates PHY mode/taps to match the new bus mode.

Risks:
- PHY sideband access uses very short polling timeouts; slow PHY responses fail the entire init/reprogram path.
- `arasan_select_phy_clock()` uses `host->mmc_host_ops.hs400_enhanced_strobe` presence as part of mode selection, which is unusual and easy to misunderstand.
- Many return values from `arasan_phy_set()` are ignored by the caller `arasan_select_phy_clock()`.

Study notes:
- Treat this as a PHY companion to the PCI core, not a full host driver.
- The important artifact is the mode table encoded in `arasan_select_phy_clock()`.
