# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/util.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/util.h`
- Purpose: declarations and tiny inline accessors for the Quantenna utility helpers.
- Important symbols: `qtnf_sta_list_size`, `qtnf_sta_list_empty`, plus station-list function prototypes.
- Dependencies: `core.h` for `struct qtnf_sta_list`, `struct qtnf_vif`, `struct qtnf_sta_node`.
- Integration role: light shared utility surface for the rest of the qtnfmac driver.
- Risks: the inlines expose raw list/atomic state and inherit the same caller-side locking assumptions as `util.c`.
- Study notes: `qtnf_sta_list_size()` uses `atomic_read`, so it is cheap but not a substitute for consistent traversal locking.
