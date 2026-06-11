# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_dsfield.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_dsfield.sh`
Purpose: tc `pedit` selftest for IPv4 TOS / IPv6 traffic-class rewriting of DSCP and ECN bits on ingress and egress; important symbols are `do_test_pedit_dsfield*`, the `flower action pedit ex munge ...` rules, and ingress probes on `$h2`; it depends on `lib.sh` for topology and `tc_common.sh` for rule-hit polling; study notes: the script deliberately starts packets with TOS `0x7d` so zero-setting of subfields is observable, and it disables bridge netfilter when present to avoid interference.
