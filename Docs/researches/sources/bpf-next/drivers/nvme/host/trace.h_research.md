# Research: sources/bpf-next/drivers/nvme/host/trace.h

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/host/trace.h`
- Purpose: Declares NVMe host tracepoints and ties the decode helpers into `TRACE_EVENT` definitions.
- Important symbols/configuration:
  - Function declarations for the parsers in `trace.c`.
  - `parse_nvme_cmd` macro dispatches to admin/NVM/fabrics decoding based on `opcode` and `qid`.
  - Tracepoints:
    - `nvme_setup_cmd`: captures disk, controller id, queue id, opcode/fctype, CID, NSID, metadata flag, and CDW10-15 bytes.
    - `nvme_complete_rq`: logs result/retries/flags/status at completion.
    - `nvme_async_event`: logs async event class.
    - `nvme_sq`: logs SQ head/tail state.
  - `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE` configure generated trace code inclusion.
- Dependencies:
  - Linux tracepoint infrastructure, `trace_seq`, and NVMe core structs/macros (`nvme_req`, `nvme_req_qid`, opcode-name helpers).
- Integration role:
  - Produces generated trace definitions via `<trace/define_trace.h>`.
  - Used by host code paths that emit NVMe command/completion tracing.
- Risks / tricky areas:
  - `TP_fast_assign` copies raw command dwords from `cmd->common.cdws`; changes to command layout assumptions must stay consistent with trace decoders.
  - `parse_nvme_cmd` depends on a `trace_seq *p` symbol existing in the `TP_printk` context; this is idiomatic tracepoint code but macro-coupled.
- Study notes:
  - This header is the authoritative schema for trace payload fields; `trace.c` only formats subsets of those fields.
  - `__assign_disk_name` intentionally tolerates missing disks by zero-filling the field.
