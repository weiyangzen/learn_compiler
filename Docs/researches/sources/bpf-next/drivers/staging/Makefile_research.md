# Research: sources/bpf-next/drivers/staging/Makefile

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/Makefile`
Staging-directory build map: wires config symbols to subdirectories and always includes `media/` from this subtree. It integrates Kconfig selections into kbuild object recursion. Study notes: `axis-fifo/` is controlled by `CONFIG_XIL_AXIS_FIFO`, while many other staging trees are similarly opt-in.
