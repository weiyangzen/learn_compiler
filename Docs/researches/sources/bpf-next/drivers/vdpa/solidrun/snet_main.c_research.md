# Research: sources/bpf-next/drivers/vdpa/solidrun/snet_main.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/solidrun/snet_main.c`
Purpose: main SolidRun PCI/vDPA driver covering PF config discovery, VF instantiation, virtqueue/IRQ setup, feature negotiation, config writeback to the DPU, and device lifecycle.

Important symbols/configuration: `snet_config_ops` is the vDPA ops table; `psnet_read_cfg()` parses the PF-published BAR config and discovers per-VF device definitions; `snet_write_conf()` serializes negotiated runtime state into the DPU’s host config area and waits for signature clear as ACK; PF and VF have separate probe/remove paths.

Dependencies/integration: uses helpers from `snet_ctrl.c`, shared structs/macros from `snet_vdpa.h`, PCI SR-IOV/MSI-X APIs, and optionally hwmon creation. PF owns global config and possibly IRQ vectors; VF becomes the registered vDPA device.

Risks: the host-written config ABI is manual and packed by offsets, so host/DPU layout mismatches are critical; `snet_write_conf()` writes `*(u32 *)&vq_state` for config v2+, so only the first 32 bits of `struct vdpa_vq_state` are serialized here; PF IRQ-index allocation is global and order-sensitive via `next_irq`; BAR detection polls for a magic signature and can fail if firmware is late or misconfigured.

Study notes: unlike the Marvell/PDS drivers, this one reads a firmware-described device catalog from the PF BAR and then matches VFs by `vfid`, making PF config parsing the key starting point.
