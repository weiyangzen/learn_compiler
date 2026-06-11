# Research: sources/bpf-next/tools/testing/selftests/lsm/lsm_list_modules_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lsm/lsm_list_modules_test.c`
Purpose: validates `lsm_list_modules()` syscall error handling and ordering/content against `/sys/kernel/security/lsm`.

Important symbols/configuration: tests for null size, null ids, undersized buffer, invalid flags, and `correct_lsm_list_modules`; switch maps numeric `LSM_ID_*` values to expected sysfs names.

Dependencies: `linux/lsm.h`, common syscall wrapper/helpers, kselftest harness.

Integration role: checks the module enumeration ABI that other LSM syscall tests depend on.

Risks: mapping table only covers IDs visible in this file; unknown future IDs become `"INVALID"` and would fail comparison even if kernel behavior is correct but newer than test.

Study notes: comparison uses advancing `cp` through the NUL/newline-separated sysfs string order, so order is part of the ABI expectation here.
