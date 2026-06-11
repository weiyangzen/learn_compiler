# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre_keys.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre_keys.sh`
Purpose: flat GRE test for asymmetric `ikey`/`okey` settings over IPv4; important symbols are the mirrored key assignments and the same `ping_test`/MTU coverage as other variants; integration is via `ipip_lib.sh` parameterized tunnel creation; risk is mostly copy-paste maintenance, not novel logic.
