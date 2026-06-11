# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_ca.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ca.c`
- Purpose: EN50221 Conditional Access adapter implementation for Mantis boards, covering attribute memory, CAM I/O, slot reset/shutdown, slot polling, and registration.
- Important symbols: CA callbacks `mantis_ca_read_attr_mem`, `mantis_ca_write_attr_mem`, `mantis_ca_read_cam_ctl`, `mantis_ca_write_cam_ctl`, `mantis_ca_slot_reset`, `mantis_slot_status`; lifecycle `mantis_ca_init`, `mantis_ca_exit`.
- Dependencies: `mantis_hif_*` helpers for CAM access, DVB CA core, event manager init/exit, mantis PCI state and waitqueues.
- Integration role: exposes the Mantis CAM slot to DVB core and links IRQ-driven host-interface events to EN50221 operations.
- Risks: implementation only supports `slot == 0`; reset is timing-based; poll status trusts `ca->slot_state`; many operations are thin wrappers over lower-level HIF functions, so failures propagate directly.
- Study notes: this file is the CA-facing control layer; the actual CAM transport logic is elsewhere (`mantis_hif`, `mantis_link`, event manager).
