# Research: sources/bpf-next/drivers/net/wireless/st/Makefile

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/Makefile`
- Build entry for the ST wireless subtree.
- Only exports `cw1200/` when `CONFIG_CW1200=y/m`.
- Integration role: this is the handoff from the vendor directory into the actual driver subtree.
