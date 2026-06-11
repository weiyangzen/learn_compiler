# Research: sources/bpf-next/drivers/accel/habanalabs/goya/goya_hwmgr.c

Source group: `group-000986-5cab67f7ee9a`
Grouped report: `Docs/researches/groups/group-000986-5cab67f7ee9a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/goya/goya_hwmgr.c`
- Purpose: Goya hardware-management/sysfs layer for PLL frequency control and a small amount of board metadata exposure.
- Important symbols/configuration: `goya_set_pll_profile()` applies high/low/last frequency presets via firmware for the MME, TPC, and IC PLLs. The sysfs handlers around `mme_clk`, `tpc_clk`, `ic_clk`, `*_curr`, `pm_mng_profile`, and `high_pll` define the user-visible control surface. `infineon_ver` exposes a VRM-related firmware field from `cpucp_info`.
- Dependencies: depends on generic runtime checks (`hl_device_operational()`), firmware frequency RPCs (`hl_fw_get_frequency`, `hl_fw_set_frequency`), the `goya_device` PM state from `goyaP.h`, and synchronization with `hdev->fpriv_list_lock` plus delayed work owned by `goya.c`.
- Integration role: `goya_add_device_attr()` publishes the attribute groups consumed by the common driver, making Goya clock control and VRM version visible under the device sysfs interface.
- Risks: user-provided frequencies and `high_pll` values are parsed but not range-validated here; correctness is delegated to firmware or deeper layers. PM mode changes are concurrency-sensitive: manual/auto switching is coordinated with compute-context state and delayed work, so regressions here can cause surprising frequency changes under load.
- Study notes: the PM policy is split across files. This file exposes the knobs, but the actual automatic downclock behavior comes from `goya_set_freq_to_low_job()` in `goya.c`, and individual clock stores are intentionally blocked while `pm_mng_profile == PM_AUTO`.
