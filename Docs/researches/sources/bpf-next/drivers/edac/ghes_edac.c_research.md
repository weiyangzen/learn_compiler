# Research: sources/bpf-next/drivers/edac/ghes_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/ghes_edac.c`
- Purpose: bridge ACPI APEI/GHES memory error reports into the EDAC memory-controller reporting path.
- Important symbols: `struct ghes_pvt`, global `ghes_pvt` protected by `ghes_lock`, DMI-derived `ghes_hw`, DIMM enumeration via `enumerate_dimms()`/`assign_dmi_dimm_info()`, notifier callback `ghes_edac_report_mem_error()`, registration functions `ghes_edac_register()`/`ghes_edac_unregister()`.
- Dependencies: ACPI GHES, DMI/SMBIOS helpers, CPER memory error helpers (`cper_mem_err_*`), EDAC raw error interface (`edac_raw_mc_handle_error()`).
- Integration role: synthesizes a single logical `mem_ctl_info` from SMBIOS DIMM inventory, then translates asynchronous firmware-reported CPER memory sections into EDAC error descriptors with labels/location text.
- Risks: only one global logical controller is supported; multiple GHES devices share refcounted registration rather than distinct MCs. Error handling uses shared fixed-size buffers (`msg[80]`, `other_detail[400]`) guarded by a spinlock, so truncation is expected for verbose firmware detail.
- Study notes: when SMBIOS is missing, the driver creates a fake one-DIMM topology and warns loudly; that fallback is visible behavior, not just an internal shortcut.
