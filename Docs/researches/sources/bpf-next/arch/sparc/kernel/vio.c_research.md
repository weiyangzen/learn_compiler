# Research: sources/bpf-next/arch/sparc/kernel/vio.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/vio.c`
- Purpose: sun4v virtual I/O bus implementation: device matching, hotplug/modalias, MDESC discovery, device creation/removal, IRQ setup, and bus registration.
- Important symbols/config: `vio_match_device()`, `vio_device_probe/remove()`, `vio_create_one()`, `vio_vdev_node()`, `vio_fill_channel_info()`, `vio_set_intr()`, `vio_init()`, `vio_bus_type`, MDESC notifiers for `"virtual-device-port"` and `"domain-services-port"`.
- Dependencies/integration: uses MDESC APIs, OF node lookup, Linux driver core, and sun4v hypervisor helpers like `sun4v_build_virq()` and `sun4v_vintr_set_valid()`.
- Risks/study notes: device identity mixes MDESC node info, cfg-handle, and OBP node association. One visible code risk is `vio_init()` returning `err` after successful setup even though `err` was last set to `-ENODEV`, which looks inconsistent with expected initcall success behavior.
