# Research: sources/bpf-next/drivers/net/ipvlan/Makefile

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipvlan/Makefile`
- Purpose: Kbuild wiring for the ipvlan driver objects.
- Important symbols/config: builds `ipvlan.o` under `CONFIG_IPVLAN`, `ipvtap.o` under `CONFIG_IPVTAP`; conditionally folds `ipvlan_l3s.o` into `ipvlan-objs` when `CONFIG_IPVLAN_L3S` is enabled.
- Integration: the composite object layout matches the header’s `#ifdef CONFIG_IPVLAN_L3S` API surface.
- Study note: useful anchor when mapping which C files must exist for different feature configs.
