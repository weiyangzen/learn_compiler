# Research: sources/bpf-next/drivers/pci/remove.c

Source group: `group-002963-c3b396b5afd7`
Grouped report: `Docs/researches/groups/group-002963-c3b396b5afd7_research.md`

## `sources/bpf-next/drivers/pci/remove.c`

Purpose: teardown path for PCI devices and buses. It separates “stop/unbind” from “destroy/remove,” handles child buses depth-first, and cleans up sysfs/proc/OF, DOE/IDE/TSM state, resources, and host-bridge bookkeeping.

Important symbols/configuration:
- `pci_free_resources()` releases any resource whose `parent` is still linked.
- `pci_stop_dev()` is the logical stop/unbind phase: disable PME activity, check the “added” state, release driver binding, detach proc/sysfs entries, and remove OF node association.
- `pci_destroy_dev()` is the structural removal phase: mark removed once, tear down DOE/NPEM/TSM/IDE/ASPM state, `device_del()`, remove from bus list under `pci_bus_sem`, free resources, and drop the final device reference.
- `pci_stop_bus_device()` and `pci_remove_bus_device()` recurse through subordinate buses. Stop uses `list_for_each_entry_safe_reverse()` specifically to handle SR-IOV PF/VF list mutation safely.
- Public entry points:
  - `pci_stop_and_remove_bus_device()`
  - `pci_stop_and_remove_bus_device_locked()`
  - `pci_stop_root_bus()`
  - `pci_remove_root_bus()`
  - `pci_remove_bus()`

Dependencies/integration role:
- Integrates with driver core (`device_release_driver`, `device_del`, `device_unregister`), proc/sysfs, Open Firmware hooks, SR-IOV device topology, DOE/NPEM/TSM/IDE helpers, ASPM, and generic PCI rescan/remove locking.
- Root-bus removal also coordinates host bridge lifecycle and, when enabled, generic PCI domain number release (`CONFIG_PCI_DOMAINS_GENERIC`).

Risks:
- Ordering is the whole point here: unbind must happen before structural deletion; children must be stopped/removed before parent buses/devices disappear.
- The code relies on state bits like `pci_dev_test_and_clear_added()` and `pci_dev_test_and_set_removed()` to make repeated removal safe; callers bypassing the intended API would risk double teardown.
- Resource release is shallow by design (`if (res->parent)`), so correctness depends on prior resource tree setup.

Study notes:
- “stop” and “remove” are intentionally distinct phases. That split is important for hot-remove, SR-IOV PF/VF teardown, and host bridge shutdown.
- Reverse iteration in `pci_stop_bus_device()` is a key subtlety; it is there solely because PF teardown can delete VFs and mutate the child list.
