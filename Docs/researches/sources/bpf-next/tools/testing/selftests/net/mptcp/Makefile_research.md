# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/Makefile

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/Makefile`
Build/packaging manifest for MPTCP selftests: defines shared include flags, enumerates shell test programs, native helper binaries (`mptcp_connect`, `mptcp_diag`, etc.), and additional shipped files (`mptcp_lib.sh`, `settings`). It depends on the general selftests `../../lib.mk` and exposes `../lib.sh` and `../lib/sh/*.sh` as includes for shell tests. Risks are mostly maintenance-related: helper/test lists must stay in sync with scripts that assume binaries exist. Study note: `EXTRA_CLEAN := *.pcap` reflects optional capture artifacts from the shell harness.
