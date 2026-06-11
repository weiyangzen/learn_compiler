# Research: sources/bpf-next/net/batman-adv/bitarray.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/bitarray.c`
- Purpose: maintains the sliding receive window for sequence numbers used by batman-adv packet tracking.
- Important symbols: `batadv_bitmap_shift_left()` wraps `bitmap_shift_left`; `batadv_bit_get_packet()` classifies sequence deltas into slightly old, slightly new, much newer, and restart/delayed cases.
- Dependencies/integration: uses `BATADV_TQ_LOCAL_WINDOW_SIZE`, `BATADV_EXPECTED_SEQNO_RANGE`, bitmap helpers, and `batadv_dbg()` for anomaly reporting; callers provide `seq_num_diff` and decide whether to `set_mark`.
- Risks/study notes: correctness depends on callers computing `seq_num_diff` consistently and on window-size constants matching protocol expectations; the `void *priv` cast to `batadv_priv` is loose typing used only for debug logging.
