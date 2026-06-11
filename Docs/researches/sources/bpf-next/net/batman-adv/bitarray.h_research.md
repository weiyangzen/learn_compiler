# Research: sources/bpf-next/net/batman-adv/bitarray.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/bitarray.h`
- Purpose: inline helpers for querying and marking the sequence-number bitmap, plus the exported window-update routine.
- Important symbols: `batadv_test_bit()` checks whether `curr_seqno` is inside the tracked window of `last_seqno`; `batadv_set_bit()` marks a relative offset if within bounds.
- Dependencies/integration: relies on `test_bit`, `set_bit`, and `BATADV_TQ_LOCAL_WINDOW_SIZE`; these helpers are the low-level primitives used by OGM/broadcast duplicate tracking code.
- Risks/study notes: window math is intentionally relative to the newest sequence number; negative or too-large offsets silently no-op, so callers must treat failed marks as drops rather than errors.
