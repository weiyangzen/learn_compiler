# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_ctx.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ctx.h`
- Purpose: common execution ABI/driver-side structures for hw contexts, ERT-like command headers, and scheduler jobs.
- Key symbols/config: opcodes/states (`ERT_START_CU`, `ERT_START_NPU`, `ERT_CMD_CHAIN`, preempt variants), payload structs (`amdxdna_cmd_start_npu`, `amdxdna_cmd_chain`, `amdxdna_cmd_preempt_data`), `amdxdna_hwctx`, `amdxdna_sched_job`, and inline command state helpers.
- Dependencies/integration: consumed by context, GEM, and device-specific execution code; command header bitfields mirror userspace-visible BO payload layout.
- Risks/study notes: flexible payload structs make ABI parsing sensitive to BO size validation; `fw_ctx_id` is a `u32` but set to `-1` during init, so callers must treat it as sentinel-by-convention.
