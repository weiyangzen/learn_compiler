# Research: sources/bpf-next/tools/testing/selftests/net/netdev-l2addr.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netdev-l2addr.sh`
Purpose: checks netdevsim L2 address fields (`address`, `broadcast`, `permaddr`) and validates setting/querying them through JSON `ip` output. Important symbols are helper `get_addr()`, `create_netdevsim*` helpers from `lib.sh`, and negative coverage for a broadcast permanent address. Dependencies: `lib.sh`, `jq`, `ip`, netdevsim support. Risks/study notes: compact test with one failure accumulator; assumes JSON schema stability from `ip -j link`.
