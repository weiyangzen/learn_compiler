# Research: sources/bpf-next/drivers/video/screen_info_pci.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/screen_info_pci.c`
- Purpose: ties firmware framebuffer `screen_info` to a backing PCI display device and tracks framebuffer BAR relocation.
- Important symbols/config: global relocation state (`screen_info_lfb_pdev`, BAR index, original resource start, offset); `screen_info_apply_fixups()` rewrites `screen_info` base if the PCI resource moved; exported `screen_info_pci_dev()`.
- Dependencies: `sysfb_primary_display.screen`, PCI fixup infrastructure, resource translation with `pcibios_bus_to_resource()`, and `screen_info_resources()`.
- Integration role: early PCI header fixup records the device/resource containing the firmware framebuffer so later sysfb users can associate or relocate it correctly.
- Risks: relocation is only applied when size/offset validation passes; invalid relocations merely disable usefulness by warning; logic only applies to linear framebuffer-capable types.
- Study notes: `DECLARE_PCI_FIXUP_CLASS_HEADER()` makes detection happen during PCI enumeration, before ordinary consumers ask for the device.
