# Research: sources/bpf-next/tools/testing/selftests/bpf/test_tcpbpf.h

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcpbpf.h`
- Purpose: shared state layout for TCP BPF tests.
- Important symbols/config:
  - `struct tcpbpf_globals` packs counters and tunables like retransmits, segment counters, bytes, close events, saved SYN flags, and window clamps.
- Dependencies: none besides C preprocessing.
- Integration role: ABI contract for a global map/shared state between userspace tests and BPF-side logic.
- Risks:
  - Pure layout ABI; field order and widths must remain synchronized with BPF object expectations.
- Study notes: no behavior lives here; use it as a map value schema reference.
