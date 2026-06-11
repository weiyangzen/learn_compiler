# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_lib.sh`
Purpose: shared convenience layer for GRE mirror tests, mapping generic mirror helpers onto GRE-specific device naming (`h3-$tundev`) and adding VLAN/STP variants; important symbols are `quick_/fail_/full_test_span_gre_dir*` and `full_test_span_gre_stp*`; it depends on `mirror_lib.sh` and implicitly on globals such as `h1`, `h2`, `h3`, and `swp1`; study note: this file is mostly naming/adaptation glue, so correctness hinges on consistent topology conventions across callers.
