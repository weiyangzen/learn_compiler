# Research: sources/bpf-next/drivers/xen/xen-pciback/pci_stub.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/pci_stub.c`
- Purpose: core Xen PCI stub/backend driver that “seizes” host PCI devices, keeps them detached from normal host drivers, and hands them to Xen pciback/frontends later via Xenbus.
- Important symbols/config: `PCISTUB_DRIVER_NAME`, module param `hide`, global lists `pcistub_device_ids`, `pcistub_devices`, deferred init via `seized_devices` and `initialize_devices`, AER/remove coordination via `pcistub_sem`, and sysfs driver attrs like `new_slot`, `remove_slot`, `quirks`, `permissive`, `allow_interrupt_control`.
- Key data structures: `pcistub_device_id` stores requested BDF matches; `pcistub_device` wraps `pci_dev` with `kref`, per-device spinlock, optional owning `xen_pcibk_device *pdev`, and optional ACPI GSI.
- Dependencies: Linux PCI core, Xen hypercalls (`PHYSDEVOP_prepare_msix`, `PHYSDEVOP_release_msix`), Xen ownership helpers, Xenbus for AER guest failure signalling, and pciback config-space helpers from `conf_space*`.
- Integration role: probe path matches hidden/overridden devices, allocates `xen_pcibk_dev_data`, snapshots PCI config, resets/disables devices, and exposes them to backend code; release paths restore saved state and clear Xen ownership; AER callbacks forward recovery phases to guest pcifront through shared memory/event channel.
- Concurrency model: global spinlocks guard device-id/device lists; per-device spinlock protects `pdev` attachment; `pcistub_sem` serializes AER with remove/reconfigure; krefs manage lifetime across backend/device handoff.
- Risks: lots of lock ordering and lifetime sensitivity around `pcistub_put_pci_dev`, AER wait/wakeup, and Xenbus-triggered removal; some cleanup paths assume `pci_get_drvdata()` exists; sysfs knobs like `permissive` and interrupt control deliberately weaken isolation/safety.
- Study notes: follow the main lifecycle `pcistub_probe -> pcistub_seize -> pcistub_init_device -> xen_pcibk_export_device -> pcistub_put_pci_dev/pcistub_remove`; AER flow centers on `common_process()` and flag handshakes in shared info.
