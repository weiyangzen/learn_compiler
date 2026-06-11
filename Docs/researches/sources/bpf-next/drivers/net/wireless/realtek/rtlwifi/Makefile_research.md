# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/Makefile

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/Makefile`
- Purpose: build graph for the `rtlwifi` core and transport/chip subdirectories.
- Important symbols/configuration: `rtlwifi-objs` builds the common core from `base.o`, `cam.o`, `core.o`, `debug.o`, `efuse.o`, `ps.o`, `rc.o`, `regd.o`, `stats.o`; `rtl_pci` and `rtl_usb` wrap bus-specific code.
- Integration role: ties Kconfig selections to actual object/subdirectory inclusion, including common chip libraries and `btcoexist/`.
- Dependencies: driven entirely by `CONFIG_RTLWIFI*`, `CONFIG_RTL8192*`, `CONFIG_RTL8723*`, `CONFIG_RTLBTCOEXIST`, etc.
- Risks: composition is spread across many subdirs; understanding a built module requires combining Kconfig selects with these `obj-*` rules.
- Study notes: for control flow, treat `rtlwifi` as the common library and each chip subdir as the hardware specialization layer.
