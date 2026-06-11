# Research: sources/bpf-next/include/linux/mtd/inftl.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/inftl.h`
- Purpose: kernel-side structures and helpers for Inverse NAND FTL block translation.
- Key symbols: `struct INFTLrecord` embeds `mtd_blktrans_dev`, media geometry, mapping tables (`PUtable`, `VUtable`), erase tracking, and OOB helpers `inftl_read_oob()`/`inftl_write_oob()`.
- Dependencies/integration: depends on `blktrans`, `mtd`, `nftl`, and userspace-visible `inftl-user.h`; used by block-translation drivers layered over raw flash. Risk/study notes: mapping tables and geometry fields are runtime-critical, and this is kernel-only (`#error` outside `__KERNEL__`).
