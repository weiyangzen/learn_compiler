# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_topo_3d1c.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_topo_3d1c.sh`
Thin extension of `bond_topo_2d1c.sh` that adds a third slave/MAC and overrides `setup_prepare()` to add `eth2`/`s2`. Risk note: it sources `bond_topo_2d1c.sh` by bare relative name, so execution context must keep the script directory as cwd or source path.
