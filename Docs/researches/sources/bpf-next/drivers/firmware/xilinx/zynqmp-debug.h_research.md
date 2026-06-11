# Research: sources/bpf-next/drivers/firmware/xilinx/zynqmp-debug.h

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-debug.h`
- Purpose: tiny integration header for the debugfs helper module.
- Important symbols/config: exposes `zynqmp_pm_api_debugfs_init()`/`zynqmp_pm_api_debugfs_exit()` when `CONFIG_ZYNQMP_FIRMWARE_DEBUG` is reachable, otherwise compiles to inline no-ops.
- Dependencies/integration: uses `IS_REACHABLE()` so built-in/module combinations still behave correctly.
- Risks/study notes: this header is only a compile-time gate; all runtime behavior lives in `zynqmp-debug.c`.
