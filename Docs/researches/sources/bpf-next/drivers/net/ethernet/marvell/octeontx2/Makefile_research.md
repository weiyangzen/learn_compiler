# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/Makefile

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/Makefile`
- Purpose: top-level build wiring for the OcteonTX2 driver subtree.
- Important symbols/config: `CONFIG_OCTEONTX2_MBOX` and `CONFIG_OCTEONTX2_AF` both pull in `af/`; `CONFIG_OCTEONTX2_PF` pulls in `nic/`.
- Dependencies/integration/risk: AF mailbox objects are split so the `af/` directory can build minimal mailbox support or the full AF manager. Risk is build-graph coupling: the same directory serves two configs with different object lists.
