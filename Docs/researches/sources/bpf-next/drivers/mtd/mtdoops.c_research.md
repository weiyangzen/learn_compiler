# Research: sources/bpf-next/drivers/mtd/mtdoops.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdoops.c`
- Purpose: persistent oops/panic logger that writes kernel log snapshots into an MTD partition as fixed-size records.
- Key symbols/config: module params `record_size`, `mtddev`, `dump_oops`; `mtdoops_hdr` prefixes each record with sequence, magic, and timestamp; `find_next_position()` scans existing records; `mtdoops_write()` uses `mtd_panic_write()` for panic paths and scheduled work for non-panic dumps.
- Dependencies/integration/risk: uses the kmsg dump API, MTD notifiers, erase/write primitives, and bad-block handling. Risks include tight assumptions (`record_size` multiple of 4096, device under 8 MiB, at least two eraseblocks) and the fact that panic-path persistence depends on the underlying driver implementing `_panic_write`.
