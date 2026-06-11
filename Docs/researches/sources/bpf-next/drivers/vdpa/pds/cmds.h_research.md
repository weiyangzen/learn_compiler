# Research: sources/bpf-next/drivers/vdpa/pds/cmds.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/cmds.h`
Purpose: prototypes for the Pensando adminq command wrapper layer.

Important symbols/configuration: declares the hardware init/reset/status/MAC/max-VQ-pairs/queue-init/queue-reset interfaces used by `vdpa_dev.c`.

Dependencies/integration: included by the vDPA device implementation; no local data structures are defined here.

Risks/study notes: small surface area makes the adminq API easier to trace; all stateful behavior is in `cmds.c` and firmware ABIs.
