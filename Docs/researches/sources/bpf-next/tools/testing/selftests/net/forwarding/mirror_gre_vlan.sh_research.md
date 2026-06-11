# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_vlan.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_vlan.sh`
Purpose: tests mirror-to-GRE when the underlay route points at a VLAN device rather than a plain port; important config is manual creation of `$swp3.555`/`$h3.555`, host routes through that VLAN, and the standard `full_test_span_gre_dir()` checks; it depends on GRE mirror topology plus common mirror helpers; study note: only `gretap` is covered here, not `ip6gretap`.
