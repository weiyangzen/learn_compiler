# Research: sources/bpf-next/drivers/crypto/ccree/cc_request_mgr.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_request_mgr.h`
- Purpose: request-manager public API.
- Important symbols: init/fini entry points, async `cc_send_request()`, sync `cc_send_sync_request()`, init-only `send_request_init()`, and `complete_request()` for IRQ-side completion scheduling.
- Integration role: this is the submission boundary used heavily by `cc_hash.c` and SRAM initialization code.
- Dependencies: pulls in `cc_hw_queue_defs.h` so callers can allocate and fill `struct cc_hw_desc` sequences.
- Risks: interface is intentionally low-level; callers must manage descriptor correctness, request lifetime, and callback semantics themselves.
