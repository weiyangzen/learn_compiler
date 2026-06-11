# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pkt_md_access.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pkt_md_access.c`
- Purpose: smaller TC test-run smoke test for packet metadata access.
- Key symbols/config: loads `./test_pkt_md_access.bpf.o`, uses `pkt_v4`, `repeat = 10`, and checks only `err` and `retval`.
- Dependencies/integration: same `bpf_prog_test_load()`/`bpf_prog_test_run_opts()` flow as `pkt_access.c`, using `network_helpers.h`.
- Risks/study notes: narrow coverage; useful mainly as a minimal verifier/runtime regression for metadata reads.
