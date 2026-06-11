# Research: sources/bpf-next/drivers/s390/block/dasd_erp.c

Source group: `group-003152-83fefa28f5c3`
Grouped report: `Docs/researches/groups/group-003152-83fefa28f5c3_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_erp.c`

Purpose: generic DASD error-recovery-program support. It allocates/free ERP requests from device-local memory pools, provides the default retry action and chain unwinding, and centralizes sense logging hooks.

Important symbols/configuration:
- Allocation lifecycle: `dasd_alloc_erp_request`, `dasd_free_erp_request`.
- Default recovery policy: `dasd_default_erp_action` retries until `cqr->retries` is exhausted, refreshing `lpm` unless the request is path-verification-only.
- Default post-processing: `dasd_default_erp_postaction` frees chained ERP requests and maps overall ERP success/failure back onto the original request.
- Logging helpers: `dasd_log_sense`, `dasd_log_sense_dbf`.

Dependencies:
- Uses `dasd_int.h` core types and device chunk allocators.
- Defers protocol-specific sense dumping to the active discipline via `device->discipline->dump_sense[_dbf]`.

Integration role:
- This file is discipline-agnostic infrastructure. ECKD and FBA plug these helpers into their `erp_action`/`erp_postaction` hooks, and device-specific ERP code can chain requests around this base behavior.

Risks:
- Hard `BUG_ON` size limits assume ERP command/data payloads fit within one page each.
- ERP chain ownership is strict: `refers`/`function` must be valid, and list removal/free ordering must match producer expectations.
- The default action is intentionally simple; devices needing richer recovery must override it correctly or they will just retry/fail.

Study notes:
- Treat this as lifecycle glue rather than hardware logic.
- The key mental model is “ERP requests wrap an original CQR via `refers`, then `postaction` collapses the chain back down.”
