# Research: sources/bpf-next/fs/dlm/rcom.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/rcom.c`
- Purpose: builds, sends, and receives DLM recovery communications (RCOM) such as STATUS, NAMES, LOOKUP, and LOCK copy messages.
- Important symbols: `create_rcom()` / `create_rcom_stateless()`, `dlm_rcom_status()`, `dlm_rcom_names()`, `dlm_send_rcom_lookup()`, `dlm_send_rcom_lock()`, `dlm_receive_rcom()`.
- Dependencies: `midcomms` for stateful/reliable sends, `lowcomms` for stateless sends, recovery helpers, directory/master lookup functions, slot serialization from `member.c`.
- Integration role: the control plane for recovery barriers and master/lock reconstruction, with sync-reply tracking via `ls_rcom_seq`, `LSFL_RCOM_WAIT`, and `ls_recover_buf`.
- Risks: synchronous retry-on-timeout loops can spin during unstable cluster conditions; message acceptance is gated by recovery phase bits and sequence numbers, so stale replies are deliberately dropped.
- Study notes: STATUS uses stateless lowcomms because early version-detection RCOMs are intentionally outside the midcomms retransmit layer.
