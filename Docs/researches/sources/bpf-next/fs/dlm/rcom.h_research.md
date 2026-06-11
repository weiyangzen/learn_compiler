# Research: sources/bpf-next/fs/dlm/rcom.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/rcom.h`
- Purpose: declarations for recovery communication send/receive helpers.
- Important symbols: status/names/lookup/lock senders, `dlm_receive_rcom()`, `dlm_send_ls_not_ready()`.
- Dependencies: opaque DLM lockspace/resource/lock structs and `struct dlm_rcom`.
- Integration role: used by recovery, receive dispatch, and lock master migration code.
- Risks: none in-file; behavior is tightly coupled to recovery stage gating in `rcom.c`.
- Study notes: API separates normal recovery traffic from the special “lockspace not ready” reply path.
