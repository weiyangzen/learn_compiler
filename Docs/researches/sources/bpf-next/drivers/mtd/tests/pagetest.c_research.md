# Research: sources/bpf-next/drivers/mtd/tests/pagetest.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/pagetest.c`
- Purpose: tests NAND page-level read/write integrity across eraseblocks plus several “cross-talk” style scenarios.
- Important symbols/configuration: `write_eraseblock()` fills an eraseblock with pseudo-random data; `verify_eraseblock()` reads two pages at a time to catch boundary issues; `crosstest()`, `erasecrosstest()`, and `erasetest()` probe page-buffer/dataRAM contamination and erase correctness.
- Dependencies: NAND MTD geometry, shared helpers, and pseudo-random data generation.
- Integration role: end-to-end validation of page programming and reading, including subtle controller state issues rather than only simple round-trip integrity.
- Risks: destructive to the whole target device. Several tests assume at least one or two good eraseblocks and depend on data reproducibility from the PRNG seed.
- Study notes: `verify_eraseblock()` deliberately performs unrelated reads before the target read, indicating this module is also hunting controller/cache state leakage bugs.
