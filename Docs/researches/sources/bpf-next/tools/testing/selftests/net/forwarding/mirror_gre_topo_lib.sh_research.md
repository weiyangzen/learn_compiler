# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_topo_lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_topo_lib.sh`
Purpose: topology library extending the generic mirror topology with source and sink GRE devices on the switch and H3; important symbols are `mirror_gre_topo_{h3,switch}_{create,destroy}` and the `gt4/gt6` plus `h3-gt4/h3-gt6` tunnel setup; it depends on `mirror_topo_lib.sh` and `lib.sh` tunnel helpers; integration role is the reusable baseline for most GRE mirror scripts.
