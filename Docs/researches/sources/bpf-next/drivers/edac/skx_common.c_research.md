# Research: sources/bpf-next/drivers/edac/skx_common.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/skx_common.c`
- Purpose: shared EDAC support library for `skx_edac` and newer Intel server EDAC drivers. It centralizes bus mapping, DIMM/NVDIMM enumeration, ADXL firmware decoding, MCE handling, debugfs injection, and teardown.
- Important symbols/config: global decode state is `driver_decode` plus `skx_show_retry_rd_err_log`; ADXL setup is `skx_adxl_get()/put()` with `component_indices[]` and `adxl_nm_bitmap`; `skx_get_all_bus_mappings()` builds `dev_edac_list`; `skx_register_mci()` allocates/registers EDAC controllers; `skx_mce_check_error()` is the main MCE notifier implementation.
- Dependencies/integration: binds EDAC core, PCI enumeration, ACPI NFIT/DMI for NVDIMM sizing, ACPI ADXL DSM via `linux/adxl.h`, x86 MCE, NUMA/topology, and UV-system special handling. Exported symbols are intended to be reused by multiple Intel EDAC modules.
- Risks: extensive hidden global state (`dev_edac_list`, decode callbacks, TOLM/TOHM, ADXL buffers) means ordering matters; ADXL and native decode can disagree, especially for 2LM/GNR, and the code has explicit correction logic for one such case; cleanup must pair all PCI refs and EDAC allocations correctly.
- Study notes: `skx_mce_output_error()` shows the final EDAC-visible message format; `skx_get_dimm_info()` and `skx_get_nvdimm_info()` are the key population routines; `CONFIG_EDAC_DEBUG` adds synthetic decode injection through debugfs.
