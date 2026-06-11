# Research: sources/bpf-next/drivers/mtd/nftlmount.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nftlmount.c`
- Purpose/integration: NFTL mount/recovery path: locates `ANAND` media headers, allocates `EUNtable`/`ReplUnitTable`, interprets boot records and bad blocks, validates chains, checks fold marks, reformats invalid/unreferenced blocks, and initializes free-block accounting.
- Dependencies/risks/study: depends on NFTL OOB structures and helpers from `nftlcore.c`; recovery policy is conservative and formatting-heavy. Study `find_boot_record()`, `NFTL_formatblock()`, and `NFTL_mount()`; risks include old-style error handling, metadata trust boundaries, and comments acknowledging ambiguity around interrupted folds and power-fail cases.
