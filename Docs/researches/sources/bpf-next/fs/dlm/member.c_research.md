# Research: sources/bpf-next/fs/dlm/member.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/member.c`
- Purpose: manages lockspace membership, node slot assignment/generation tracking, and stop/start transitions around recovery.
- Important symbols: slot helpers `dlm_slots_version()`, `dlm_slot_save()`, `dlm_slots_copy_in/out()`, `dlm_slots_assign()`; membership helpers `dlm_recover_members()`, `dlm_ls_stop()`, `dlm_ls_start()`.
- Dependencies: `lowcomms` for eager connection bring-up, `midcomms` for member add/remove, `recoverd` coordination, `rcom` status pings, config node lists from `dlm_config_nodes()`.
- Integration role: bridges cluster membership changes into both communications layers and recovery state, building ordered member lists and weighted node arrays used elsewhere.
- Risks: slot generation/assignment logic is strict and aborts on mismatches; membership updates must report all changes before aborting recovery; several paths assume consistent `comm_seq` and config snapshots.
- Study notes: low-nodeid optimization is central: one node aggregates slot information, others poll it; `ls_recv_active` and requestqueue blocking in `dlm_ls_stop()` are key to recovery race avoidance.
