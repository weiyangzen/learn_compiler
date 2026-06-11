# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_cls_redirect.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_cls_redirect.c`
Purpose: freplace program for a classifier redirect path using a sockmap lookup/update and explicit sock release. Important symbols are `sock_map` and `freplace_cls_redirect_test()`; dependencies are sockmap lookup semantics and `bpf_sk_release()`, with risk in reference handling if adapted.
