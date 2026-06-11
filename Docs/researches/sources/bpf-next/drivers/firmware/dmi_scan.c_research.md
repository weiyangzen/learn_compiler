# Research: sources/bpf-next/drivers/firmware/dmi_scan.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/dmi_scan.c`
- Purpose: kernel DMI/SMBIOS discovery and decode path. It scans EFI-provided SMBIOS entry points or legacy memory ranges, parses records, caches system identity strings, onboard device metadata, and DIMM metadata, and exposes raw tables in sysfs.
- Important symbols: `dmi_scan_machine()`, `dmi_present()`, `dmi_smbios3_present()`, `dmi_decode_table()`, `dmi_setup()`, `dmi_walk()`, `dmi_check_system()`, `dmi_find_device()`, `dmi_get_date()`. Exported globals include `dmi_kobj`, `dmi_available`; exported helpers include `dmi_get_system_info()`, `dmi_memdev_*()`.
- Configuration/dependencies: uses EFI config tables when `EFI_CONFIG_TABLES` is set, otherwise optional non-EFI fallback behind `CONFIG_DMI_SCAN_MACHINE_NON_EFI_FALLBACK`. Depends on arch hooks like `dmi_early_remap()` and on sysfs/kobject infrastructure.
- Integration role: foundational firmware identity service used by later match tables and by CPER memory-location decoding (`dmi_memdev_name()`/size/type helpers). Also publishes `/sys/firmware/dmi/tables/{smbios_entry_point,DMI}`.
- Risks: robust against malformed firmware, but still trusts many byte offsets from SMBIOS structures; memory device parsing uses fixed structure offsets and version-length guards, so malformed lengths are a key study point. `dmi_len` may be trimmed during decode, affecting later raw table exposure.
