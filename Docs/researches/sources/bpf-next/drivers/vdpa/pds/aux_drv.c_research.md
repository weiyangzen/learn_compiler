# Research: sources/bpf-next/drivers/vdpa/pds/aux_drv.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/aux_drv.c`
Purpose: auxiliary-bus entrypoint for the Pensando/AMD vDPA VF device. It allocates per-VF state, fetches management capabilities, probes virtio-modern BAR layout, registers/unregisters the vDPA management device, and manages debugfs lifecycle.

Important symbols/configuration: `pds_vdpa_probe()` wires up `struct pds_vdpa_aux`; `pds_vdpa_device_id_check()` constrains probing to Pensando vDPA VFs; `vp_modern_probe()` discovers virtio modern config; `pds_vdpa_cleanup()/init()` register the auxiliary driver and debugfs root.

Dependencies/integration: depends on the PDS auxiliary bus/core/adminq headers, `vp_modern_probe()` from virtio PCI modern support, and management info from `pds_vdpa_get_mgmt_info()` in `vdpa_dev.c`.

Risks: cleanup path frees IRQ vectors on `err_free_mgmt_info`, so `pds_vdpa_get_mgmt_info()` must have allocated them or cleanup may be asymmetrical; `remove()` assumes `vdpa_aux->pdsv` may exist and calls `pds_vdpa_release_irqs()` accordingly; only one auxiliary ID is supported.

Study notes: this file is the handoff layer from Pensando’s PF/VF infrastructure into generic virtio-modern and vDPA code. Actual vDPA device creation happens later via the management callbacks.
