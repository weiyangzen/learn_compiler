# Research: sources/bpf-next/drivers/phy/samsung/Makefile

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/Makefile`
- Purpose: maps Kconfig symbols to concrete Samsung PHY driver objects.
- Important symbols/config: composite objects `phy-exynos-ufs.o` and `phy-exynos-usb2.o` aggregate SoC-specific sources; single-file drivers are wired directly with `obj-$()`.
- Dependencies: driven entirely by Kconfig symbols from the sibling `Kconfig`.
- Integration role: centralizes which per-SoC calibration/config files are linked into the shared UFS and USB2 drivers.
- Risks: USB2 and UFS support are split between common frontends and SoC data files, so missing a `phy-*-y += ...` line would silently drop runtime support even if the frontend driver builds.
- Study notes: `phy-exynos-usb2.o` is a stitched object made from `phy-samsung-usb2.o` plus selected SoC backends; UFS uses the same pattern.
