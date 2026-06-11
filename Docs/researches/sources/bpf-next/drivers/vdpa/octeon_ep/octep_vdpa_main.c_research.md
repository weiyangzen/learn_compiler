# Research: sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa_main.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa_main.c`
Purpose: top-level Marvell Octeon vDPA PCI driver. It manages PF/VF probing, SR-IOV setup, vDPA management device registration, vDPA device creation, and IRQ routing.

Important symbols/configuration: `octep_vdpa_ops` exposes the vDPA config ops; `octep_vdpa_setup_task()` asynchronously waits for VF BAR readiness, maps caps BAR, reads hardware caps, and registers `vdpa_mgmt_dev`; PF helpers shrink/expand BAR exposure for VF partitioning; `octep_vdpa_intr_handler()` maps shared MSI-X vectors to rings round-robin.

Dependencies/integration: uses `octep_vdpa_hw.c` for all device-specific MMIO operations, Linux PCI/SR-IOV APIs, and core vDPA registration (`vdpa_mgmtdev_register`, `_vdpa_register_device`). The driver presents a management interface on VFs and uses PF-side mailbox BAR signaling to provision them.

Risks: interrupt handler breaks after first matching queue callback on a vector, so simultaneous pending notifications on other mapped queues may wait for another interrupt; setup relies on a workqueue polling a mailbox signature for up to 5 seconds; BAR shrinking/assignment logic is hardware-layout-specific; warning text in `octep_vdpa_dev_add()` mentions `VIRTIO_F_ACCESS_PLATFORM`, but `octep_verify_features()` does not enforce it.

Study notes: this driver is split between PF orchestration and VF vDPA functionality. The PF mostly enables SR-IOV and hands each VF a BAR slice; the VF later self-registers as a vDPA management device.
