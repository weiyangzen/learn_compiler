# Research: sources/bpf-next/fs/ubifs/replay.c

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/replay.c`
- Purpose: replays the journal at mount by scanning log reference nodes, discovering buds, optionally recovering last buds, authenticating replay data, sorting replay entries by sequence number, and applying them to the in-memory TNC and lprops state.
- Important symbols: `struct replay_entry` and `struct bud_entry` hold deferred work; `replay_log_leb()` scans log LEBs and builds the bud list; `replay_bud()` scans a bud and converts nodes into replay entries; `authenticate_sleb()` verifies per-bud authentication coverage; `apply_replay_list()` commits sorted replay actions into the TNC; `set_buds_lprops()` fixes post-replay bud free/dirty/taken state.
- Dependencies: log scanning/recovery, TNC add/remove operations, key helpers, fscrypt names, hash/HMAC helpers, lprops mutation, journal-head write buffers, and size-recovery accumulation when `need_recovery` is set.
- Integration role: this is the main bridge from on-flash journal state to reconstructed in-memory index state during mount, before normal commits resume.
- Risks: replay order is entirely sequence-number driven and must be strictly monotonic; authenticated replay allows trailing unauthenticated nodes only on the last bud, which is a power-cut compromise; bud dirty/free accounting is derived from scanned nodes and can temporarily diverge from prior lprops expectations; `inode_still_linked()` handles the O_TMPFILE relink corner case.
- Study notes: `is_last_bud()` contains compatibility logic for older UBIFS behavior with an empty trailing bud; truncation replay uses a synthetic `UBIFS_TRUN_KEY`; replay updates `c->bi.uncommitted_idx` from dirty znode count so budgeting works immediately after mount.
