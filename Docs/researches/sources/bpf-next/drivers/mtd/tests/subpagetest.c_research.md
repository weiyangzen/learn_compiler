# Research: sources/bpf-next/drivers/mtd/tests/subpagetest.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/subpagetest.c`
- Purpose: tests NAND subpage programming/reading behavior, including repeated variable-length subpage writes.
- Important symbols/configuration: `subpgsize = writesize >> subpage_sft`; `write_eraseblock()` writes two subpages; `write_eraseblock2()` writes growing multiples of the subpage size; `verify_eraseblock_ff()` checks erased blocks return `0xff`.
- Dependencies: NAND MTD with meaningful `subpage_sft`, direct `mtd_read/mtd_write`, PRNG, and shared helpers.
- Integration role: validates drivers that expose smaller-than-page write granularity and proper ECC/readback behavior for those accesses.
- Risks: destructive to the whole device and strongly NAND-specific. Bitflip-corrected reads are logged but accepted, which is reasonable for NAND but can mask degrading media.
- Study notes: the second phase is useful because it probes many subpage-aligned lengths, not just single-subpage writes.
