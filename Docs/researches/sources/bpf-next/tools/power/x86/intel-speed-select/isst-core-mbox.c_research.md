# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst-core-mbox.c

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst-core-mbox.c`
- Purpose: mailbox/MMIO backend for API v1 platforms. It implements `struct isst_platform_ops` by translating abstract ISST operations into mailbox commands, MMIO register accesses, and a few MSR/sysfs side paths.
- Important symbols/config: `_send_mbox_command()`, `_send_mmio_command()`, `mbox_ops`, mailbox constants from `isst.h`, and runtime tuning knobs `mbox_delay` / `mbox_retries`. `mbox_get_trl_max_levels()` special-cases EMR to 5 TRL levels.
- Dependencies: `/dev/isst_interface` ioctls `ISST_IF_MBOX_COMMAND` and `ISST_IF_IO_CMD`, direct sysfs uncore frequency writes, plus `isst_send_msr_command()` for bucket info. It depends on topology helpers like `find_phy_core_num()` and `set_cpu_mask_from_punit_coremask()`.
- Integration role: backs legacy platforms selected by `isst_set_platform_ops(1)`. Higher layers call generic wrappers; this file decides when CLOS uses mailbox vs MMIO emulation and how mailbox payload bits map to `isst_*` structs.
- Risks: `mbox_is_punit_valid()` only accepts `punit == 0`, so power-domain modeling is intentionally narrow on this backend. Frequent open/ioctl/close cycles per command are expensive. Some feature interpretation is platform-specific and bit-packed, so regressions are easy if kernel ABI changes. Error handling is mixed: some failures are surfaced, others only log.
- Study notes: good anchor functions are `mbox_get_ctdp_control()`, `mbox_get_tdp_info()`, `mbox_get_pbf_info()`, `mbox_get_fact_info()`, and `mbox_pm_qos_config()`. The CLOS path is split: `CLOS_PM_QOS_CONFIG` stays mailbox-based, while other CLOS ops on non-SKX use MMIO offsets.
