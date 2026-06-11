# Research: sources/bpf-next/tools/testing/selftests/net/packetdrill/Makefile

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/packetdrill/Makefile`
Purpose: selftest manifest for packetdrill-based networking tests. It packages helper scripts (`defaults.sh`, `ksft_runner.sh`, `set_sysctls.py`, `ktap_helpers.sh`), treats every `*.pkt` file as a test program, and delegates execution/build glue to `../../lib.mk`.
