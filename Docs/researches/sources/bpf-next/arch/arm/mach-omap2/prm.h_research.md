# Research: sources/bpf-next/arch/arm/mach-omap2/prm.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm.h`
- Purpose: common PRM interface contract. It declares shared feature flags, reset-source normalization, the `prm_ll_data` vtable, and generic wrappers used across SoC families.
- Important symbols: `prm_features`, `prm_reboot_mode`, `struct prm_reset_src_map`, `struct prm_ll_data`, feature flags `PRM_HAS_IO_WAKEUP` / `PRM_HAS_VOLTAGE`, and wrapper APIs like `omap_prm_assert_hardreset()`.
- Dependencies/integration: implemented mostly by `prm_common.c`; consumed by all per-SoC PRM backends and by generic power/reset code.
- Risks/study notes: old/deprecated context-loss hooks remain part of the ABI; the common wrapper layer only works if exactly one backend successfully registers.
