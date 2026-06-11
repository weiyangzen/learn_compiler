# Research: sources/bpf-next/tools/testing/selftests/namespaces/siocgskns_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/siocgskns_test.c`
- Purpose: validates `SIOCGSKNS` for basic lookup, namespace lifetime via socket FDs, cross-`setns` behavior, listns visibility, nsfs file-handle reopening, and deep resurrection of inactive namespace owner chains.
- Important symbols/config: `SIOCGSKNS`, `FD_NSFS_ROOT`, `FILEID_NSFS`, `NS_GET_ID`, `NS_GET_USERNS`, SCM_RIGHTS socket passing, and the final multi-level `userns_L1 -> userns_L2 -> userns_L3 -> net_L3A` resurrection scenario.
- Dependencies/integration: bridges socket-owned network namespace semantics with `listns()` and `open_by_handle_at()` behavior; this is the directory’s most complete integration test across namespace APIs.
- Risks/study notes: semantics are subtle. Some tests assume a distinction between socket reachability and explicit active references from returned namespace FDs, so this file is especially useful when studying kernel resurrection rules or mismatched lifetime expectations.
