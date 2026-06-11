# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.c`
Main TPMI SST backend that maps package/partition/power-domain MMIO layouts into the legacy ISST IOCTL ABI, parses TPMI SST headers, serves CP/PP/BF/TF queries and updates, and preserves state across suspend/resume. Important symbols include `tpmi_per_power_domain_info`, `tpmi_sst_struct`, `map_partition_power_domain_id()`, `get_instance()`, many `_read_*`/`_write_*` bitfield macros, `isst_if_def_ioctl()`, and the exported lifecycle helpers; dependencies are TPMI core APIs, platform package/partition metadata, common ISST frontend registration, and `uapi/linux/isst_if.h`. Risks/study notes: this file encodes a lot of spec layout knowledge directly in macros; `sst_add_perf_profiles()` returns success on allocation failure, and `tpmi_sst_dev_resume()` writes `saved_pp_control` using `power_domain_info->sst_base` instead of `pd_info->sst_base`, which looks like a real per-domain resume bug.
