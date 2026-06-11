# Research: sources/bpf-next/drivers/mtd/tests/oobtest.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/oobtest.c`
- Purpose: verifies OOB read/write behavior, offsets, lengths, boundary checks, and cross-page/block OOB access on NAND MTD devices.
- Important symbols/configuration: module params `dev` and `bitflip_limit`; test phases in `mtd_oobtest_init()` cover whole-device OOB writes, block-at-once reads, varying offsets/lengths, out-of-range access rejection, and accesses spanning block boundaries.
- Dependencies: NAND MTD with `mtd->oobavail`, `mtd_write_oob()`, `mtd_read_oob()`, pseudo-random generators, and shared test helpers.
- Integration role: validates driver/controller handling of `MTD_OPS_AUTO_OOB` semantics and error boundaries.
- Risks: destructive to the whole selected device. Verification tolerates up to `bitflip_limit` bit differences per page, so results depend on configured tolerance. Cross-boundary assumptions are specific to drivers supporting multi-page OOB operations as issued here.
- Study notes: this file is useful for understanding the difference between partial OOB access and full `oobavail` verification, including the expectation that untouched OOB bytes remain `0xff`.
