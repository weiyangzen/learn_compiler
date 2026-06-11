# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_flower.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_flower.sh`
Purpose: tests selective GRE mirroring driven by flower destination-IP matches instead of `matchall`; important config is the extra IPs on `h1`/`h2`, `full_test_span_gre_dir_acl()`, and filter rules like `protocol ip flower dst_ip ...`; it depends on mirror GRE topology and common mirror helpers; integration role is verifying ACL-conditioned mirroring and non-mirroring paths in the same topology.
