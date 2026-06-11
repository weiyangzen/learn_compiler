# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_fail.c`
Purpose: negative verifier cases for rbtree APIs. It covers missing lock for add/remove/first, missing drop after remove, double-tree insertion, unchecked null remove result, use-after-release-on-unlock, and illegal callback behavior inside comparators. Study note: the expected messages document both ownership rules and forbidden operations inside rbtree callbacks.
