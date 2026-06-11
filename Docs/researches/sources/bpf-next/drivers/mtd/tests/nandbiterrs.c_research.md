# Research: sources/bpf-next/drivers/mtd/tests/nandbiterrs.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/nandbiterrs.c`
- Purpose: NAND ECC/controller stress test that measures recovery from increasing bit errors, either by deliberate bit clearing or repeated overwrites.
- Important symbols/configuration: module params `dev`, `page_offset`, `seed`, `mode`; `incremental_errors_test()` adds one cleared bit per subpage each round; `overwrite_test()` repeatedly rewrites the same page and records corrected-error histograms; `read_page()` derives corrected-bit counts from `mtd->ecc_stats`.
- Dependencies: raw NAND-capable MTD, helper APIs from `mtd_test.h`, and direct OOB/raw-write operations for the overwrite path.
- Integration role: exercises the full stack from NAND physics/controller ECC through MTD error reporting, unlike `mtd_nandecctest.c` which only checks the software ECC library.
- Risks: destructive to the chosen eraseblock, assumes page/subpage geometry is meaningful, and relies on `mtd->ecc_stats.corrected` deltas for reporting. It intentionally leaves the block unerased on failure for postmortem.
- Study notes: the two modes separate controller-capability testing (`mode=0`) from flash-endurance/real-world degradation probing (`mode=1`).
