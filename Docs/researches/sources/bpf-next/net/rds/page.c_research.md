# Research: sources/bpf-next/net/rds/page.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/page.c`
- Purpose: page and partial-page allocation helper for message and receive fragments, with per-CPU cached page remainders to reduce waste.
- Important symbols: per-CPU `struct rds_page_remainder`; `rds_page_remainder_alloc` chooses whole-page allocation or sub-page slices aligned to 8 bytes; `rds_page_exit` frees cached remainder pages.
- Dependencies/integration/risks: used by message copy-in and IB receive fragment allocation; assumes read-only transmission of handed-out slices; risk is subtle lifetime coupling because multiple SG entries can share one backing page via extra `get_page()` refs.
