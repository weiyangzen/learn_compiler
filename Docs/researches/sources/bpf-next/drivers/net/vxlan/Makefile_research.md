# Research: sources/bpf-next/drivers/net/vxlan/Makefile

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vxlan/Makefile`
- Purpose: Kbuild manifest for the VXLAN driver subtree.
- Important symbols/config: `obj-$(CONFIG_VXLAN) += vxlan.o` and `vxlan-objs := vxlan_core.o vxlan_multicast.o vxlan_vnifilter.o vxlan_mdb.o`.
- Dependencies/integration: when `CONFIG_VXLAN` is enabled, Kbuild links a composite `vxlan.o` from four implementation objects, separating core dataplane, multicast support, VNI filtering, and MDB handling.
- Risks: build composition only; changes here alter object inclusion and link order. Any new source file for VXLAN features must be added here or it will not be built into the module/object.
- Study notes: this is the only visible build metadata for VXLAN in the prompt, so it is the authoritative view of that submodule split within this subset.
