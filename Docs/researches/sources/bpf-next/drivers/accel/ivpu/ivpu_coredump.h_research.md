# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_coredump.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_coredump.h`
- Purpose: coredump API with build-time fallback.
- Important symbols: `ivpu_dev_coredump()` prototype and the `#ifdef CONFIG_DEV_COREDUMP` stub implementation.
- Dependencies/integration: fallback path uses `drm_info_printer()` and `ivpu_fw_log_print()` so debug visibility remains even without devcoredump support.
- Risks/study notes: behavior differs materially by config: full dump vs log-only printing.
