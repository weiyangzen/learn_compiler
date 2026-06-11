# Research: sources/bpf-next/drivers/mtd/tests/readtest.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/readtest.c`
- Purpose: simple read-only exerciser that walks all eraseblocks page by page and optionally dumps failing data/OOB.
- Important symbols/configuration: module param `dev`; `read_eraseblock_by_page()` reads main data and OOB separately; `dump_eraseblock()` emits full data and OOB dumps on failure.
- Dependencies: generic MTD, OOB APIs, and shared helper functions.
- Integration role: lightweight diagnostic for read-path correctness and for catching pages/OOB that trigger errors without modifying the medium.
- Risks: large dumps on failures can be noisy. For non-NAND devices it assumes a 512-byte page size when `writesize == 1`, which is a pragmatic fallback rather than a real hardware fact.
- Study notes: this is the least invasive of the big MTD tests and a reasonable first check before destructive tests.
