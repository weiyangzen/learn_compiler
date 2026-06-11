# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst-core-tpmi.c

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst-core-tpmi.c`
- Purpose: TPMI backend for API v2/v3 platforms. It implements the same `isst_platform_ops` contract using TPMI-specific ioctls instead of mailbox commands.
- Important symbols/config: `tpmi_process_ioctl()` is the common transport wrapper; `tpmi_ops` is the exported backend. `tpmi_get_ctdp_control()`, `tpmi_get_tdp_info()`, `tpmi_get_pbf_info()`, `tpmi_get_fact_info()`, and `tpmi_pm_qos_config()` carry most feature logic.
- Dependencies: `/dev/isst_interface` ioctls such as `ISST_IF_PERF_LEVELS`, `ISST_IF_GET_PERF_LEVEL_INFO`, `ISST_IF_GET_BASE_FREQ_INFO`, `ISST_IF_GET_TURBO_FREQ_INFO`, `ISST_IF_CORE_POWER_STATE`, and CLOS ioctls. It also scans `/sys/devices/system/cpu/intel_uncore_frequency/` for uncore tuning.
- Integration role: selected by `isst_set_platform_ops(2/3)`. It exposes richer power-domain semantics (`pkg` + `punit`) than the mailbox backend and propagates TPMI-native MHz values directly (`tpmi_get_disp_freq_multiplier()` returns `1`).
- Risks: several paths are incomplete or explicitly provisional. `tpmi_get_pwr_info()` is stubbed to zeros. `tpmi_get_get_trl()` ignores the requested TRL level and always copies level 0 data (`FIX ME`). `_set_uncore_min_max()` aborts directory scanning on some read/parse failures, so one bad entry can stop lookup. `tpmi_update_platform_param()` is currently a no-op.
- Study notes: compare this file against `isst-core-mbox.c` to see the abstract contract boundaries clearly. API v3 adds per-level support bitmasks for PBF/FACT, handled in `tpmi_get_ctdp_control()`.
