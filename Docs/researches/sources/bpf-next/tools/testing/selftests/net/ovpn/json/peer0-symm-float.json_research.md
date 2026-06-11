# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/json/peer0-symm-float.json

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/json/peer0-symm-float.json`
Purpose: golden notification stream for server-side peer `0` in symmetric-ID float mode. Content matches the float case structurally: float notifications for peers `1`-`3`, then deletion reasons `userspace` for `1`/`2` and `expired` for `3`-`6`; the study point is that the server-facing IDs remain `1`-`6` even when symmetric IDs are enabled.
