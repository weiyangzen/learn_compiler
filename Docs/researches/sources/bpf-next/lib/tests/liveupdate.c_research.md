# Research: sources/bpf-next/lib/tests/liveupdate.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/liveupdate.c`
- Purpose: in-kernel test helper for the liveupdate object/FLB path; it registers synthetic FLBs against a file handler and validates preserve/retrieve/finish plumbing.
- Important symbols: `TEST_NFLBS`, `test_flbs[]`, `TEST_FLB_MAGIC_BASE`, `test_flb_ops`, `liveupdate_test_init()`, `liveupdate_test_register()`.
- Dependencies/config: includes public `linux/liveupdate.h` plus internal `../../kernel/liveupdate/luo_internal.h`; uses `guard(mutex)` from `<linux/cleanup.h>` and module ownership via `THIS_MODULE`.
- Integration role: `liveupdate_test_init()` probes for incoming preserved objects once, then `liveupdate_test_register()` attaches all FLBs to a caller-provided `struct liveupdate_file_handler` and checks duplicate registration returns `-EEXIST`.
- Risks/study notes: this is logging-heavy and stateful via static `initialized`; it assumes `argp->flb` points into `test_flbs[]` so pointer subtraction is meaningful, and it only reports unexpected incoming-data errors instead of failing hard.
