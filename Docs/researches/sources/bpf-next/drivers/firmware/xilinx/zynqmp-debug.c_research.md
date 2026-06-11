# Research: sources/bpf-next/drivers/firmware/xilinx/zynqmp-debug.c

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-debug.c`
- Purpose: debugfs command surface for manually invoking ZynqMP PM APIs and inspecting responses.
- Important symbols: `pm_api_list` maps API names to IDs; `get_pm_api_id()` accepts either symbolic names or numeric IDs; `process_api_request()` switches over supported PM calls and formats any return data into `debugfs_buf`; file ops expose one debugfs file `pm` under `zynqmp-firmware/`.
- Dependencies/integration: depends on the public ZynqMP firmware API wrappers plus `debugfs`. `zynqmp_pm_api_debugfs_init()`/`exit()` provide the lifecycle hooks used by the core firmware driver.
- Risks/study notes: `debugfs_buf` is a single global page-sized buffer with no locking, so concurrent users can race and overwrite each other’s output. Argument parsing silently maps invalid tokens to `0` via `zynqmp_pm_argument_value()`, which is convenient for ad hoc testing but unsafe as a strict interface. This is clearly a debugging tool, not a stable ABI.
