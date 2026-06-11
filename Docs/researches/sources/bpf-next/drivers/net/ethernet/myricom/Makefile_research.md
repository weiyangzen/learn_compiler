# Research: sources/bpf-next/drivers/net/ethernet/myricom/Makefile

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/myricom/Makefile`
- Purpose: Hooks the Myricom subtree into the kernel build.
- Important symbols/configuration: `obj-$(CONFIG_MYRI10GE) += myri10ge/`.
- Dependencies: `CONFIG_MYRI10GE`.
- Integration role: Delegates real build work to the `myri10ge` subdirectory.
- Risks: None.
- Study notes: Single-driver vendor subtree in this subset.
