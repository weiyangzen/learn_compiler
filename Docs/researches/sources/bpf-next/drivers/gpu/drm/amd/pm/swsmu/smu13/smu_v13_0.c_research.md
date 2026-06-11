# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0.c

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0.c`
- Purpose: common SMU13 utility layer shared by multiple ASIC-specific backends. It centralizes firmware loading, PPT table selection, SMU table allocation, VBIOS boot-value parsing, SMC messaging helpers, DPM/fan/power controls, interrupt handling, BACO/reset flows, and generic OD/manual clock-limit logic.
- Important symbols/configuration: `MODULE_FIRMWARE(...)` declares supported PMFW blobs; `pmfw_decoded_link_speed`/`pmfw_decoded_link_width` and PCIe register constants support live link-state reads; `smu_v13_0_init_*`, `setup_pptable`, `init_smc_tables`, `get_vbios_bootup_values`, `set_allowed_mask`, `set_performance_level`, `od_edit_dpm_table`, `mode1_reset`, and `init_msg_ctl` are the core reusable entry points.
- Dependencies: heavily tied to `amdgpu`, ATOM BIOS helpers, `smu_cmn` message/table helpers, SOC15 register accessors, firmware header structs, IRQ infrastructure, and per-ASIC message/clock/workload mappings supplied by later `*_ppt.c` files.
- Integration role: ASIC-specific `ppt_funcs` tables wire many of these functions directly, so this file is the generic implementation substrate for SMU13 families rather than a standalone backend.
- Risks: behavior is highly version-gated by `amdgpu_ip_version`; many paths silently no-op when features or firmware modes are absent; resource teardown is manual and spread across many pointers; unit conversions vary (`10khz`, `MHz`, `Khz`, raw SMC payloads); in the visible snippet, `smu_v13_0_get_current_pcie_link_speed()` references `link_speed[]`, but only `pmfw_decoded_link_speed[]` is visible here, so that dependency is unresolved in this subset.
- Study notes: trace flow as `firmware load -> pptable source selection -> smc table alloc -> boot values -> feature mask -> runtime controls`; `set_performance_level()` is the main policy fan-out for common clock domains; `irq_process()` is the best summary of thermal/ACDC/event integration.
