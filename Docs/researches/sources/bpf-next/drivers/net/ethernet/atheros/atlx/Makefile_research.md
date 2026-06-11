# Research: sources/bpf-next/drivers/net/ethernet/atheros/atlx/Makefile

Source group: `group-002397-b6a868f6a643`
Grouped report: `Docs/researches/groups/group-002397-b6a868f6a643_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/Makefile`
- Purpose: Kbuild entry for the older `atlx` driver family.
- Important symbols/configuration:
  - `obj-$(CONFIG_ATL1) += atl1.o`
  - `obj-$(CONFIG_ATL2) += atl2.o`
- Dependencies: tied directly to kernel config symbols `CONFIG_ATL1` and `CONFIG_ATL2`.
- Integration role: selects which legacy Attansic/Atheros drivers are built into the kernel/module set.
- Risks: none visible beyond normal Kbuild gating.
- Study notes:
  - This is separate from `atl1e`; `atl1e` lives in its own directory and build unit.
  - `atl1.o` is a self-contained compilation unit despite internally including shared source (`atlx.c`).
