# Research: sources/bpf-next/drivers/mtd/mtdcore.h

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdcore.h`
- Purpose: small internal header exposing just enough `mtdcore` internals for `mtd_blkdevs.c`, `mtdchar.c`, and partition code.
- Key symbols/config: exports `mtd_table_mutex`, `mtd_bdi`, `__mtd_next_device()`, partition add/delete helpers, parser entry points, char-device init/cleanup, and the `mtd_for_each_device()` iterator macro.
- Dependencies/integration/risk: not a general public API; it formalizes a narrow internal contract between core-adjacent source files. Study note: if a file only needs standard MTD APIs, it should not include this header.
