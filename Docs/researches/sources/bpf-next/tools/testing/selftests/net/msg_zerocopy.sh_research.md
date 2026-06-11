# Research: sources/bpf-next/tools/testing/selftests/net/msg_zerocopy.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/msg_zerocopy.sh`
Purpose: namespace-based harness that runs `msg_zerocopy` twice per mode, once normal and once with `-z`, to compare copied vs true zerocopy behavior. Important configuration is fixed veth/dummy topology, high `optmem_max`, large MTU, chosen receive mode remapping (`packet*`/`raw_hdrincl` use raw Rx), and validation with `-Z 0` for local delivery and `-Z 1` for tx-only delivery to `dummy0`. Dependencies: `ip`, `sysctl`, working namespaces, the compiled `./msg_zerocopy` binary. Risks/study notes: relies on timing (`sleep 0.2`), shell word-splitting of `EXTRA_ARGS`, and only automates a small subset by default (`tcp`/`udp`, v4/v6).
