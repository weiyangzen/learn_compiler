# Research: sources/bpf-next/tools/testing/selftests/net/reuseaddr_ports_exhausted.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseaddr_ports_exhausted.c`
- Purpose and role: kselftest-harness coverage for connect-time autobind behavior when ephemeral ports are exhausted, specifically the reuse rules around `SO_REUSEADDR`/`SO_REUSEPORT`.
- Important symbols and dependencies: `struct reuse_opts`, reusable vs unreusable matrices, `bind_port()` which binds `127.0.0.1:0`, and three tests covering unreusable pairs, same-EUID reusable pairs, and different-EUID behavior with later `listen()` checks.
- Risks and study notes: correctness depends on the surrounding namespace/sysctl setup that collapses the ephemeral range to a single port. The reusable/unreusable tables are the real spec encoded in the test.
