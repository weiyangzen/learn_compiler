# Research: sources/bpf-next/drivers/phy/canaan/Kconfig

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/canaan/Kconfig`
Purpose: introduces build-time option `PHY_CANAAN_USB` for the Canaan K230 USB2 PHY driver.

Important symbols/configuration: `config PHY_CANAAN_USB` is `tristate`, depends on `(ARCH_CANAAN || COMPILE_TEST) && OF`, and selects `GENERIC_PHY`.

Dependencies: DT-based platform description is mandatory; no `HAS_IOMEM` dependency is declared here because the driver only needs OF/platform APIs already gated by platform support.

Integration role: enables compilation and module selection of `phy-k230-usb.o`.

Risks: minimal Kconfig surface; no explicit help about dual-PHY indexing or DT binding details.

Study notes: pair with the local `Makefile` and `phy-k230-usb.c`; this option is the only entry point for the Canaan PHY subtree.
