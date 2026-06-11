# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/select_reuseport.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/select_reuseport.c`
- Purpose: end-to-end functional test for `sk_reuseport` program selection across map types, families, socket types, bind modes, syncookies, and detach behavior.
- Key symbols/config: creates inner reuseport maps (`REUSEPORT_SOCKARRAY`, `SOCKMAP`, `SOCKHASH`) plus an `ARRAY_OF_MAPS` outer map; loads `test_select_reuseport_kern.bpf.o`; drives many scenarios through `do_test()` and validates `result_map`, `linum_map`, `data_check_map`, epoll-selected socket index, and optional sysctls `tcp_syncookies` / `tcp_fastopen`.
- Dependencies/integration: raw libbpf object APIs, socket setup, epoll, network namespaces (`netns_new`), sysctl read/write helpers, `test_select_reuseport_common.h`.
- Risks/study notes: one of the most integration-heavy tests here; failures can come from BPF logic, socket semantics, sysctl state, or namespace setup. `linum_map` is used to report BPF-side failure line numbers.
