# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/Kconfig

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/Kconfig`
- Purpose: Kconfig entry point for the MT76x0 subset, defining common code and transport-specific drivers.
- Important symbols/configuration: `MT76x0_COMMON`, `MT76x0U`, `MT76x0E`; dependencies on `MAC80211`, `USB`, and `PCI`; selection of shared `MT76x02_LIB` and USB support `MT76x02_USB`.
- Dependencies: Linux Kconfig system and the shared `mt76x02` library configuration.
- Integration role: controls which objects from `Makefile` are built and whether the MT76x0 USB or PCIe drivers appear in the kernel.
- Risks: `MT76x0_COMMON` is an internal tristate without prompt, so build composition depends on the selects being correct.
- Study notes: the split is clean: common logic lives in shared objects, transport code in `usb*.o` or `pci*.o`.
