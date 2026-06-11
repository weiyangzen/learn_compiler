# Research: sources/bpf-next/drivers/vdpa/vdpa_sim/Makefile

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_sim/Makefile`
Purpose: Kbuild manifest for the in-kernel vDPA simulator family.

Important symbols/configuration: `vdpa_sim.o` is the core; `vdpa_sim_net.o` and `vdpa_sim_blk.o` build conditionally under `CONFIG_VDPA_SIM_NET` and `CONFIG_VDPA_SIM_BLOCK`.

Dependencies/integration: core simulator logic is shared by device-class-specific management drivers.

Risks/study notes: no extra glue objects are present; device-class modules depend directly on the core.
