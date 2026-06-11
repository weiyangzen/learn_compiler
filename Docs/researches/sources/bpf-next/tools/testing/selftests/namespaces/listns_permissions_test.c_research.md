# Research: sources/bpf-next/tools/testing/selftests/namespaces/listns_permissions_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_permissions_test.c`
- Purpose: verifies `listns()` visibility rules for unprivileged callers, `CAP_SYS_ADMIN` inside user namespaces, sibling isolation, `LISTNS_CURRENT_USER`, parent/child user-namespace relationships, and capability dropping.
- Important symbols/config: `LISTNS_CURRENT_USER`, `NS_GET_ID`, `setup_userns()`, libcap APIs (`cap_get_proc`, `cap_set_proc`), and `prctl(PR_SET_NO_NEW_PRIVS, ...)`.
- Dependencies/integration: links with `-lcap` via the directory `Makefile`; uses raw `listns()` wrapper plus selftest harness.
- Risks/study notes: many tests accept coarse success conditions like “at least N namespaces” rather than exact membership. Capability mutation and repeated nested `setup_userns()` calls make behavior strongly dependent on helper semantics and kernel policy.
