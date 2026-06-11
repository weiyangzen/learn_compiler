# Research: sources/bpf-next/drivers/mtd/mtdchar.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdchar.c`
- Purpose: the main `/dev/mtdX` character-device interface, including normal/raw data I/O, OOB I/O, OTP access, partition ioctls, and NOMMU mapping helpers.
- Key symbols/config: `mtd_file_info` tracks the target `mtd_info` plus mode (`NORMAL`, `RAW`, OTP modes); `mtdchar_read()`/`write()` use `mtd_kmalloc_up_to()` to stream large transfers safely; `mtdchar_ioctl()` implements the broad ioctl surface (`MEMERASE`, `MEMREAD`, OOB variants, `MTDFILEMODE`, OTP, `BLKPG`, ECC layout/stats).
- Dependencies/integration/risk: depends deeply on `mtdcore` locking (`master.chrdev_lock`), OOB layout helpers, compat ioctls, and partition APIs. Risk is mostly interface complexity: many legacy ioctls are preserved, error semantics around ECC/raw/OOB are nuanced, and write permission checks are split between open mode and per-ioctl policy.
