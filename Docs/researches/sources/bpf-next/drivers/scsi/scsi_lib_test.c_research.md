# Research: sources/bpf-next/drivers/scsi/scsi_lib_test.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_lib_test.c`
- Purpose: KUnit coverage for `scsi_check_passthrough()` retry matching in `scsi_lib.c`.
- Important symbols: constants `SCSI_LIB_TEST_MAX_ALLOWED` and `SCSI_LIB_TEST_TOTAL_MAX_ALLOWED`; synthetic failure tables exercising exact sense matches, `SCMD_FAILURE_*_ANY` wildcards, host-byte matches, per-failure retry limits, and `total_allowed` behavior.
- Dependencies: compiled only when `CONFIG_SCSI_LIB_KUNIT_TEST` pulls this file into `scsi_lib.c`; uses `scsi_build_sense()` and a stack `struct scsi_cmnd` with a local sense buffer.
- Integration role: validates the passthrough retry policy used by `scsi_execute_cmd()` through `scsi_check_passthrough()`, especially the interaction between specific failure definitions and aggregate retry budgets.
- Risks: scope is narrow; tests do not cover blk-mq integration, SG mapping, device state changes, or EH interactions. The suite is heavily synthetic and only proves table-matching semantics.
- Study notes: useful for understanding how `struct scsi_failures` is intended to be authored by callers of `scsi_execute_cmd()`.
