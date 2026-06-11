# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_jsm_msg.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_jsm_msg.c`
- Purpose: thin wrappers around host<->firmware JSM IPC messages for doorbells, engine control, tracing, scheduling, metric streaming, DCT, and state dump.
- Important symbols: `ivpu_jsm_msg_type_to_str()` is the trace/debug decoder; each `ivpu_jsm_*` function populates `struct vpu_jsm_msg`, calls `ivpu_ipc_send_receive*()`, and extracts typed payload results where needed.
- Dependencies: `ivpu_ipc_send_receive`, `ivpu_ipc_send_receive_internal`, `ivpu_ipc_send_and_wait`, PM recovery hooks, hardware idle wait, and ABI payload layouts from `vpu_jsm_api.h`.
- Integration role: isolates wire-format details from higher-level modules like jobs, PM, tracing, and metric streaming.
- Risks: most wrappers only validate `engine == VPU_ENGINE_COMPUTE`; several functions ignore their `size`-style inputs except for bounded copy (`ivpu_jsm_dyndbg_control()` uses `strscpy`); timeout selection is per-command and behavior differs between normal and `_internal` IPC helpers.
- Study notes: HWS and OS scheduling share unregister/register plumbing but use different payloads; engine reset/resume failures escalate to full driver recovery.
