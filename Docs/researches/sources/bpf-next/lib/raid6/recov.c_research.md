# Research: sources/bpf-next/lib/raid6/recov.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov.c`
- Generic scalar RAID6 recovery: reconstructs either two missing data blocks or one data block plus P by recomputing delta syndromes and applying GF lookup tables.
- Important symbols are `raid6_2data_recov_intx1`, `raid6_datap_recov_intx1`, `raid6_recov_intx1`, and the use of `raid6_get_zero_page()` plus temporary reuse of failed-page buffers. Study note: this file is the clearest algorithmic reference for all vectorized recovery backends.
