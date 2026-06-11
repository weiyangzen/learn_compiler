# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_submit.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_submit.c`
Purpose: builds/parses low-level GSC HECI packet headers and submits kernel GSC commands through GSCCS batch buffers. Important symbols/config: `xe_gsc_emit_header()`, `xe_gsc_poison_header()`, `xe_gsc_check_and_update_pending()`, `xe_gsc_read_out_header()`, `xe_gsc_pkt_submit_kernel()`, `xe_gsc_create_host_session_id()`, and the top-byte client-ID encoding in `host_session_handle`. Dependencies/integration: depends on GSC ABI structs, `xe_map` field helpers, exec queues, BB/job submission, and fence waiting. Risks/study: only minimal size/status validation is done, kernel submits are synchronous with 1-second timeout, and pending-message handling mutates the input header in place.
