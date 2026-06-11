# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_vlan.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_vlan.sh`
Purpose: tests mirroring to a VLAN device, including a case where mirrored traffic itself is already VLAN tagged on the source path; important symbols are `test_vlan_dir()` and `test_tagged_vlan_dir()`, with capture on `$h3.555` and source traffic on `h1/h2.111`; it depends on `mirror_lib.sh`, `mirror_topo_lib.sh`, and `lib.sh` VLAN helpers; study note: the tagged test distinguishes original VLAN `111` from transport VLAN `555` and expects only the source tag to appear in the mirrored packet stream.
