# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/json/peer0-float.json

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/json/peer0-float.json`
Purpose: golden notification stream for server-side peer `0` in asymmetric-ID float mode. It expects three `peer-float-ntf` updates for moved remote IPv4 transport addresses, followed by user-triggered deletions for peers `1` and `2` and timeout-driven expirations for peers `3`-`6`. Integration is via `ovpn_compare_ntfs` diffing the YNL listener output after normalization.
