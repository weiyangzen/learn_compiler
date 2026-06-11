# Research: sources/bpf-next/include/linux/phy/omap_usb.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/omap_usb.h`
- Purpose: small OMAP USB2 PHY helper header.
- Important symbols/config: `phy_to_omapusb()` cast macro and `omap_usb2_set_comparator()`.
- Dependencies/integration: depends on generic PHY companion support via `linux/usb/phy_companion.h`; exposes one comparator-registration hook when `CONFIG_OMAP_USB2` is built.
- Risks/study notes: disabled-config behavior is explicit `-ENODEV`, so callers should handle optional hardware cleanly.
