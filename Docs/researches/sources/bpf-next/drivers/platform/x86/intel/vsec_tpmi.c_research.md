# Research: sources/bpf-next/drivers/platform/x86/intel/vsec_tpmi.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/vsec_tpmi.c`
Purpose: TPMI enumerator that parses TPMI PFS tables from a VSEC-provided MMIO region, builds per-feature auxiliary devices (`tpmi-rapl`, `tpmi-uncore`, etc.), exposes TPMI control/status helpers, and offers privileged debugfs access. Important symbols: hardware-layout structs `intel_tpmi_pfs_entry`, `tpmi_info_header`, `tpmi_feature_state`; control-path helpers `tpmi_read_feature_status()` and `tpmi_get_feature_status()`; platform mapping via `tpmi_process_info()`/`intel_vsec_set_mapping()`; and debugfs dump/write handlers. Dependencies/integration: binds auxiliary `"intel_vsec.tpmi"`, consumes `intel_vsec_device` resources, exports `tpmi_get_platform_data()`, `tpmi_get_resource_count()`, `tpmi_get_resource_at_index()`, and creates second-level auxiliary devices using `intel_vsec_add_aux()`. Risks/study notes: all TPMI control transactions are serialized by global `tpmi_dev_lock`; debugfs raw MMIO write access is intentionally gated by lockdown and `CAP_SYS_RAWIO`; unsupported or disabled TPMI IDs return `-EOPNOTSUPP` so enumeration continues rather than aborting the whole TPMI instance.
