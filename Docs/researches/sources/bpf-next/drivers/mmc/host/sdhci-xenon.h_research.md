# Research: sources/bpf-next/drivers/mmc/host/sdhci-xenon.h

Source group: `group-002325-33f5fc7cc026`
Grouped report: `Docs/researches/groups/group-002325-33f5fc7cc026_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-xenon.h`
- Purpose: Xenon-specific register definitions, controller constants, private-driver state layout, hardware variant enum, and PHY helper prototypes.
- Important symbols:
  - Register/mask definitions for system config/op control, tuning control, eMMC strobe control, retuning, DLL lock, and default frequency/tuning constants.
  - `enum xenon_variant` distinguishes `XENON_A3700`, `AP806`, `AP807`, `CP110`, `AC5`.
  - `struct xenon_priv` is the main shared state between `sdhci-xenon.c` and `sdhci-xenon-phy.c`: slot ID, tuning count, cached ios fields, clocks, PHY metadata, restore flag, hardware variant.
- Dependencies and integration:
  - Declares cross-file PHY APIs: `xenon_phy_adj`, `xenon_phy_parse_params`, `xenon_soc_pad_ctrl`.
  - Semantically defines the private per-host ABI for the Xenon platform/PHY split.
- Risks and study notes:
  - `struct xenon_priv` comments matter: `init_card_type` is only valid during initialization, while cached `bus_width/timing/clock` drive later PHY reconfiguration decisions.
  - Constants like `XENON_CTRL_HS200/HS400` and tuning masks are controller ABI; misusing them would break signaling mode selection or re-tuning behavior.
