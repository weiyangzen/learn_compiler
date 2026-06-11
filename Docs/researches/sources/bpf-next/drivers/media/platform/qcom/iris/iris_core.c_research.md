# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_core.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_core.c`
- Purpose: top-level core bring-up/tear-down around queue memory, power, firmware load/boot, and HFI system init.
- Important symbols/config: `iris_core_init()` serializes core state transitions and unwinds in strict reverse order; `iris_wait_for_system_response()` waits on `core_init_done` using `hw_response_timeout`; `iris_core_deinit()` resumes runtime PM before shutdown.
- Dependencies/integration: uses runtime PM, firmware ops, VPU power/boot helpers, queue setup, and `iris_hfi_core_init()`.
- Risks/study notes: `core->state` gates nearly everything; failed init resets state to `IRIS_CORE_DEINIT`, while timeout flips to `IRIS_CORE_ERROR`, so later callers must distinguish recoverable from terminal paths.
