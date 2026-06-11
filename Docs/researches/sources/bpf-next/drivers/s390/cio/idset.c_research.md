# Research: sources/bpf-next/drivers/s390/cio/idset.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/idset.c`
- Purpose: small bitmap-backed set implementation specialized for subchannel IDs.
- Important symbols: `idset_sch_new`, `idset_sch_add/del/del_subseq`, `idset_sch_contains`, `idset_is_empty`, `idset_add_set`.
- Dependencies: `max_ssid` from CSS code, Linux bitmap/vmalloc helpers.
- Integration role: utility for tracking large sets of subchannels compactly.
- Risks: `idset_sch_del_subseq()` clears from a start position to the end of the current SSID’s ID range only; callers must not assume cross-SSID clearing.
- Study notes: storage is `num_ssid * num_id` bits flattened as `ssid * num_id + id`.
