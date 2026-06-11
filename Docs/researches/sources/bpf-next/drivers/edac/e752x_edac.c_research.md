# Research: sources/bpf-next/drivers/edac/e752x_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/e752x_edac.c`
- Purpose and integration: PCI EDAC driver for Intel E7520/E7525/E7320/I3100 memory controllers; it manages controller setup, DRAM error decode, optional scrub-rate control, and generic PCI error reporting through EDAC.
- Important symbols and dependencies: per-chip `e752x_devs[]`, large register map for function 0/1 and ICH5R, `e752x_pvt` for remap/map state, `e752x_error_info` for latched first/next error snapshots, and decode helpers for global, hub/NSI, sysbus, membuf, and DRAM events; `e752x_init_csrows()` sizes rows/channels and sets `EDAC_SECDED` vs `EDAC_S4ECD4ED`; `set_sdram_scrub_rate()` / `get_sdram_scrub_rate()` use hardware-specific lookup tables.
- Risks and study notes: probe may forcibly unhide device 0 function 1 depending on `force_function_unhide`, which the file itself treats as BIOS-sensitive; multiple `FIXME` comments remain around row mapping, i3100 rank mapping, and assumptions about memory type; the driver assumes effectively one controller instance and stores global PCI EDAC state in `e752x_pci`.
