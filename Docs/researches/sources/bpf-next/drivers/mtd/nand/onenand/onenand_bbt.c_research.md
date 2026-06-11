# Research: sources/bpf-next/drivers/mtd/nand/onenand/onenand_bbt.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_bbt.c`
- RAM-only OneNAND bad-block-table support: scans OOB markers, builds `bbm->bbt`, and supplies `isbad_bbt()` to the generic core. `onenand_default_bbt()` allocates `struct bbm_info` and chooses the default pattern.
- Important symbols: `create_bbt()`, `onenand_memory_bbt()`, `onenand_isbad_bbt()`, `onenand_scan_bbt()`, `largepage_memorybased`; 2 bits per block are stored, with table size derived from `chipsize >> (erase_shift + 2)`. It depends on core exports like `onenand_bbt_read_oob()`, `onenand_block()`, and Flex region stepping.
- Risks/study notes: only RAM BBT construction is visible here, not on-flash persistence; `create_bbt()` uses `scanlen = 0`, so the buffer indexing logic is non-obvious and worth rechecking carefully during maintenance; Flex stepping uses erase-region geometry rather than a fixed shift.
