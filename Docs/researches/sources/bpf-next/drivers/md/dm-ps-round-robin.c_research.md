# Research: sources/bpf-next/drivers/md/dm-ps-round-robin.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-ps-round-robin.c`
- Purpose: simplest multipath selector, cycling through currently valid paths in order.
- Important symbols: `rr_add_path()` stores a per-path `repeat_count` but normalizes any value over `1` back to `1`; `rr_select_path()` picks the head of `valid_paths` and moves it to the tail; `rr_fail_path()` / `rr_reinstate_path()` shuttle paths between valid and invalid lists.
- Dependencies: DM path-selector API, list/spinlock primitives.
- Integration role: baseline selector with no load or latency awareness, useful as a simple fairness policy.
- Risks: there is no I/O start/end accounting, so it cannot react to path slowness or load. `repeat_count` exists mainly for old interface compatibility, not actual weighted rotation in this implementation.
- Study notes: this file is useful as the control case for comparing richer selectors; the data model is intentionally minimal.
