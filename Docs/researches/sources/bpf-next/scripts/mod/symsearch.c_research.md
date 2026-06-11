# Research: sources/bpf-next/scripts/mod/symsearch.c

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/mod/symsearch.c`
Builds a sorted per-ELF symbol search table so modpost can find the nearest symbol to an address quickly during section-mismatch reporting. `symsearch_init`, `symsearch_find_nearest`, and the `syminfo` table are the key pieces; it depends on `modpost.h` symbol validity helpers, and the main subtlety is ARM Thumb address normalization plus deduplication of equal-address symbols for stable lookup results.
