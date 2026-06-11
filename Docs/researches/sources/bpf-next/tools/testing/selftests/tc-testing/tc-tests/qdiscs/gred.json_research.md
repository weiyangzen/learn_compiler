# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/gred.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/gred.json`
Purpose: setup/change coverage for `gred`, including virtual queue setup and one DP-specific change. Important symbols are `setup vqs 10 default N`, `grio`, `limit`, `ecn`, `harddrop`, then a `change` command with `DP 1 probability 0.1` and RED thresholds (`min/max/burst/avpkt/bandwidth`). Dependencies: `nsPlugin` only. Integration role: validates that GRED’s two-stage configuration model is accepted and echoed correctly. Risks/study notes: the change test is the only one that inspects per-VQ text (`vq 1 prio ...`), so it is the main behavioral anchor in this file.
