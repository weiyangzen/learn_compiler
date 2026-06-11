# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_coredump.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_coredump.c`
- Purpose: create a devcoredump snapshot after firmware/boot failures.
- Important symbols: `CRASH_DUMP_HEADER`, `CRASH_DUMP_HEADERS_SIZE`, `ivpu_dev_coredump()`.
- Dependencies/integration: depends on `ivpu_fw_log_print()`, firmware version string, and BO sizes/CPU mappings for critical and verbose FW logs; called from boot failure path in `ivpu_drv.c`.
- Risks/study notes: allocates `4K + FW_VERSION_HEADER_SIZE + log buffer sizes` via `vmalloc`; dump content size depends on configured verbose log buffer and can be large. It emits only `pi.offset`, so truncation is governed by printer output, not raw allocation.
