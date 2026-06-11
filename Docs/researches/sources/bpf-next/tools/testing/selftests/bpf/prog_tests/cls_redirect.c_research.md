# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cls_redirect.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cls_redirect.c`
- Purpose: constructs encapsulated GUE-like packets for IPv4/IPv6 and TCP/UDP, then verifies a TC redirect/decap program either decapsulates or forwards based on connection knowledge and hop count. Shared logic lives in `build_input()`, `test_cls_redirect_common()`, and `tests[]`.
- Dependencies/integration: uses connection setup helpers from `network_helpers.h`, packet/header structs from `progs/test_cls_redirect.h`, and three implementations (`inlined`, `subprogs`, `dynptr`) via separate skeletons. Risks/study notes: packet synthesis is precise and easy to misread; success is inferred from output-size shrinkage, so this is sensitive to program output contract.
