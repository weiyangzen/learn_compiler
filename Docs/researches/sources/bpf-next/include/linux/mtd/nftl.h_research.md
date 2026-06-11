# Research: sources/bpf-next/include/linux/mtd/nftl.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nftl.h`
- Purpose: kernel-side structures and helpers for NAND Flash Translation Layer.
- Key symbols: block sentinel values (`BLOCK_NIL`, `BLOCK_FREE`, etc.), `struct NFTLrecord` with mapping tables and erase bookkeeping, mount/format/OOB helper prototypes, major/minor constants.
- Dependencies/integration: block-translation layer over MTD using `mtd_blktrans_dev`; also imports userspace-visible `nftl-user.h`. Risk/study notes: comments show some legacy baggage (`lastEUN should be suppressed`), suggesting old semantics preserved for compatibility.
