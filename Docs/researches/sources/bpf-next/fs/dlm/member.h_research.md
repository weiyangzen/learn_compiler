# Research: sources/bpf-next/fs/dlm/member.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/member.h`
- Purpose: declarations for membership and slot-management APIs.
- Important symbols: `dlm_ls_stop/start()`, `dlm_recover_members()`, slot copy/assign helpers, `dlm_lsop_recover_done()`.
- Dependencies: opaque reliance on `struct dlm_ls`, `struct dlm_recover`, `struct dlm_member`, `struct dlm_rcom`, `struct dlm_slot`.
- Integration role: used by recovery, lockspace management, and rcom handling.
- Risks: header is straightforward; any mismatch between slot API callers and on-wire `rcom_config` layout will surface at runtime, not compile time.
- Study notes: function naming cleanly splits control-plane membership from slot serialization.
