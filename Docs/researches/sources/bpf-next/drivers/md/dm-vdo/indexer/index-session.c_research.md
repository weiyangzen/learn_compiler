# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index-session.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index-session.c`
- Purpose: session/state machine around an index instance, mediating open/close/suspend/resume/destroy and asynchronous request admission. Important flags are `IS_FLAG_*`; key flows are `uds_open_index()`, `uds_launch_request()`, `uds_suspend_index_session()`, `uds_resume_index_session()`, `uds_close_index()`, `uds_destroy_index_session()`.
- Dependencies and integration: uses `index.c` for actual index lifecycle, request queues for callbacks, config creation, and condition-variable wrappers from `indexer.h`. It is the main public API implementation layer and serializes state transitions with `request_mutex` plus a separate `load_context` for rebuild suspension.
- Risks/study notes: `get_index_session()` increments `request_count` before checking state, so all error paths must release correctly; disabled state is sticky after any request failure until close/reopen. Suspend/resume logic has two interacting state machines (`state` and `load_context.status`), so races around rebuild interruption are the main area to study.
