# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/load_bytes_relative.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/load_bytes_relative.c`
- Purpose: exercises a cgroup skb program that uses relative packet-byte loading helpers, validating success via a result map after a real socket connection.
- Important symbols/config: joins cgroup `/load_bytes_relative`, loads raw object `./load_bytes_relative.bpf.o` as `BPF_PROG_TYPE_CGROUP_SKB`, finds program `load_bytes_relative`, and checks `test_result[0] == 1`.
- Dependencies/integration: uses `network_helpers` for a server/client connection and manual libbpf object/program/map lookup APIs instead of a generated skeleton.
- Risks/study notes: minimal cleanup-on-goto structure; demonstrates classic pre-skeleton selftest style and how network traffic is used to validate a map side effect.
