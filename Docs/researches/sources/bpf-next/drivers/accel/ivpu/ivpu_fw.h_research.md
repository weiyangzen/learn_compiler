# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_fw.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw.h`
- Purpose: firmware state container and small FW helper API.
- Important symbols: `struct ivpu_fw_info` with BOs, runtime addresses, version, boot modes, trace config, preemption buffer sizes, RO section, scheduler mode, heartbeat; inline helpers `ivpu_fw_is_warm_boot()` and `ivpu_fw_preempt_buf_size()`.
- Dependencies/integration: shared state passed between FW parser/loader, boot logic, debugfs, coredump, and IPC/JSM layers.
- Risks/study notes: many fields mirror firmware header values directly; callers must treat them as validated only after `ivpu_fw_init()`.
