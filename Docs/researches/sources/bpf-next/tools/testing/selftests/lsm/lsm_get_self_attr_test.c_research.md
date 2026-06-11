# Research: sources/bpf-next/tools/testing/selftests/lsm/lsm_get_self_attr_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lsm/lsm_get_self_attr_test.c`
Purpose: kselftest coverage for `lsm_get_self_attr()` argument validation and returned context content.

Important symbols/configuration: `next_ctx()` advances variable-length `struct lsm_ctx`; tests validate null pointers, too-small buffer, invalid flags/attrs, `LSM_FLAG_SINGLE` semantics, and compare returned contexts against `/proc/self/attr/*` data.

Dependencies: syscall wrappers from `common.h`, `linux/lsm.h`, kselftest harness, helper functions `read_proc_attr()` and `attr_lsm_count()`.

Integration role: primary behavioral test for multi-context LSM attribute retrieval ABI.

Risks: assumes returned context ordering matches `lsm_list_modules()`/proc attr expectations; comparisons against proc attr are partial because some attrs may be unset or unsupported.

Study notes: count expectations are built dynamically from `lsm_list_modules()` IDs, avoiding hardcoding a specific stack.
