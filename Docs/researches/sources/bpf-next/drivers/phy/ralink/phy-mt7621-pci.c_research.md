# Research: sources/bpf-next/drivers/phy/ralink/phy-mt7621-pci.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/ralink/phy-mt7621-pci.c`
- Purpose: MediaTek MT7621 PCIe PHY driver that configures SSC/PLL parameters using a regmap over MMIO, with optional pipe-reset bypass for revision E2.
- Important symbols/config: `mt7621_set_phy_for_ssc()` is the main analog tuning routine and branches on XTAL rate. `mt7621_bypass_pipe_rst()` applies a SoC revision quirk. `mt7621_phy_rmw()` deliberately avoids `regmap_write_bits()` because the author found masked writes unreliable for this hardware.
- Dependencies/integration: generic PHY, regmap MMIO, system clock, DT PHY xlate with `<dt-bindings/phy/phy.h>`, and `soc_device_match()` for the E2 quirk.
- Runtime behavior: `.init` optionally bypasses pipe reset then programs SSC-related PLL fields; `.power_on/.power_off` just enable or disable the PHY via force-mode bits, optionally mirroring to the second port offset.
- Risks/study notes: the driver exposes only one `struct phy` and uses `of_xlate` to mutate `has_dual_port` based on the caller’s phandle argument, so port selection is stateful rather than per-instance. That is compact, but it means the shared PHY object carries request-specific state.
