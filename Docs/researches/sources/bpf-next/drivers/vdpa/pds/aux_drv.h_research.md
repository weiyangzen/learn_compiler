# Research: sources/bpf-next/drivers/vdpa/pds/aux_drv.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/aux_drv.h`
Purpose: shared declarations for the Pensando auxiliary-driver layer.

Important symbols/configuration: `struct pds_vdpa_aux` is the central per-VF object, holding the auxiliary parent, `vdpa_mgmt_dev`, optional live `pds_vdpa_device`, fetched `ident`, VF ID, debugfs dentry, virtio-modern device wrapper, and interrupt count.

Dependencies/integration: included by probe, command, debugfs, and vDPA device code; it bridges Pensando PF/VF metadata with generic vDPA and virtio-modern access.

Risks/study notes: lifetime is important because `pdsv` is optional and created/deleted dynamically through management ops rather than at auxiliary probe time.
