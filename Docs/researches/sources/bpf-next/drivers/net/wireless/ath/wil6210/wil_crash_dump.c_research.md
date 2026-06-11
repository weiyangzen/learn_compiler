# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/wil_crash_dump.c

Source group: `group-002770-582094b660b8`
Grouped report: `Docs/researches/groups/group-002770-582094b660b8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/wil_crash_dump.c`
Purpose: firmware crash-dump extraction into Linux `devcoredump`. It computes the contiguous dump bounds over selected firmware mappings, copies mapped device memory under lock, and publishes the result to userspace diagnostics.

Important symbols/configuration:
- `wil_fw_get_crash_dump_bounds` scans `fw_mapping[]` entries marked `crash_dump` to compute `host_min` and total dump span.
- `wil_fw_copy_crash_dump` validates destination size, blocks against suspend via `mem_lock` and status bits, then copies each crash-dump section with `wil_memcpy_fromio_32`.
- `wil_fw_core_dump` allocates with `vzalloc`, invokes copy, and hands ownership to `dev_coredumpv`.

Dependencies/integration:
- Relies on global `fw_mapping[]` contents declared in `wil6210.h`; actual mapping population happens elsewhere.
- Uses `wil->csr`, `HOSTADDR()`, and `mem_lock` from core state.
- Integrates with Linux device coredump infrastructure.

Risks:
- Dump layout is a sparse mapping flattened into one contiguous blob using `host_min` offsets; consumers need external knowledge of section placement.
- Copy is refused during suspend/resume windows, so crash collection can be skipped under unlucky timing.
- `BUILD_BUG_ON(ARRAY_SIZE(fw_mapping) == 0)` only guarantees nonempty array, not that entry 0 is `crash_dump`; current logic seeds bounds from entry 0 regardless.

Study notes:
- This file is small but worth pairing with `fw_mapping` definitions elsewhere to understand what memory regions are actually preserved.
- The lock/state checks show the intended safe pattern for raw device-memory reads.
