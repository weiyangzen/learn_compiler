# Research: sources/bpf-next/arch/x86/xen/platform-pci-unplug.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/platform-pci-unplug.c`
- Purpose: coordinates unplugging emulated platform/NIC/disk devices in Xen HVM guests and exposes whether PV frontends should be considered present/usable.
- Important symbols: `check_platform_magic()`, `xen_has_pv_devices()`, `xen_has_pv_nic_devices()`, `xen_has_pv_disk_devices()`, `xen_has_pv_and_legacy_disk_devices()`, `xen_unplug_emulated_devices()`, boot parameter parser `xen_emul_unplug`.
- Behavior: probes the Xen platform PCI I/O protocol, negotiates/validates it, derives default unplug policy based on whether PV frontends/platform PCI support are compiled in, and writes unplug flags to the Xen I/O port.
- Dependencies/integration: HVM guest path, Xen platform PCI protocol constants, and frontend-availability helpers like `xen_must_unplug_nics()`/`xen_must_unplug_disks()`.
- Risks: policy is mode-sensitive: PVH skips unplug entirely, HVM may run with mixed legacy/PV devices, and host blacklisting/protocol mismatch suppresses unplug. User-supplied `xen_emul_unplug=` flags can force surprising combinations.
- Study notes: the `xen_platform_pci_unplug` latched state is later used as the runtime answer for “does this guest have PV devices?”.
