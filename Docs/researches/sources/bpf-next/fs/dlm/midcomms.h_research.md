# Research: sources/bpf-next/fs/dlm/midcomms.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/midcomms.h`
- Purpose: public API for reliable DLM communications and mid-layer node introspection.
- Important symbols: message validation/processing entry points, `dlm_midcomms_get_mhandle()` / `dlm_midcomms_commit_mhandle()`, lifecycle controls, resend/close helpers, debug/introspection getters.
- Dependencies: opaque `struct midcomms_node`, `struct dlm_mhandle`.
- Integration role: consumed by recovery, rcom, lock/message senders, and startup/shutdown code.
- Risks: commit/get APIs require strict pairing because SRCU unlock is deferred into commit.
- Study notes: `rawmsg_send()` is explicitly debug-oriented and bypasses most higher-level type safety.
