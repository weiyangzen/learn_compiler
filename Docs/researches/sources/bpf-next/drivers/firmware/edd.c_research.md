# Research: sources/bpf-next/drivers/firmware/edd.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/edd.c`
- Purpose: exposes BIOS EDD disk metadata gathered earlier in x86 boot via sysfs under firmware/EDD nodes.
- Important symbols: `struct edd_device`, `struct edd_attribute`, `edd_show_*()` attribute renderers, `edd_has_edd30()`, `edd_get_pci_dev()`, `edd_device_register()`, `edd_init()/edd_exit()`.
- Dependencies: global boot-populated `edd` data (`edd_info`, MBR signatures), sysfs `kobject`/`kset`, PCI lookup helpers, block/device headers. Module registers at `late_initcall`.
- Integration role: converts firmware INT13/EDD data into per-disk sysfs attributes like `host_bus`, `interface`, geometry, `raw_data`, and optional symlink to matching PCI device.
- Risks: firmware strings and parameter blocks may be inconsistent; EDD 3.0 detection relies on magic key, fixed `device_path_info_length == 44`, and checksum over a byte range. PCI matching assumes domain 0 and only `"PCI"`/`"XPRS"` style paths.
