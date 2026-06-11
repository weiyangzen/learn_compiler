# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/cmd_parser.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/cmd_parser.c`
- Purpose: command scanner/shadower for guest ring buffers, batch buffers, WA contexts, and engine contexts; enforces a per-command whitelist, audits guest addresses, patches unsafe operations, and synthesizes some display/event behavior.
- Important symbols/config: large `cmd_info[]` table indexed via hashed opcode lookup; `parser_exec_state`; entrypoints `intel_gvt_scan_and_shadow_ringbuffer()`, `intel_gvt_scan_and_shadow_wa_ctx()`, `intel_gvt_scan_engine_context()`, `intel_gvt_update_reg_whitelist()`; command handlers for LRI/LRM/LRR/SRM, `PIPE_CONTROL`, `MI_BATCH_BUFFER_START/END`, `MI_DISPLAY_FLIP`, `MI_FLUSH_DW`, and address auditing.
- Dependencies/integration: pulls in engine/ring/LRC/GTT/MMIO/display register headers, workload shadow buffers, GGTT/PPGTT translation, tracepoints, and vGPU MMIO metadata. It sits on the security boundary between guest command streams and host GPU execution.
- Risks/study notes: this is highly device-specific and stateful code with many implicit invariants; unknown or explicitly forbidden commands return health-significant errors (`-EBADRQC`, `-EFAULT`, `-EPERM`); batch shadowing copies guest memory into shmem GEM objects and reuses original GMAs for interpretation; `display_helpers.h` is used because some register macros expect pipe semantics; several commands are allowed with no handler, so coverage comes from table curation as much as from logic.
