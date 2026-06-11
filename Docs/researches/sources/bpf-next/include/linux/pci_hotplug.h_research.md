# Research: sources/bpf-next/include/linux/pci_hotplug.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pci_hotplug.h`
Thin hotplug-core interface for PCI slot management. It defines the callback table hotplug drivers implement and the registration lifecycle for exposing a physical slot to the generic hotplug core.

- Important symbols/configuration:
  - `struct hotplug_slot_ops`: operational callbacks such as `enable_slot`, `disable_slot`, LED/status queries, and optional `reset_slot`.
  - `struct hotplug_slot`: public-facing slot wrapper tying ops to the core-managed `struct pci_slot`, module owner, and module name.
  - Registration APIs: `__pci_hp_register()`, `__pci_hp_initialize()`, `pci_hp_add()`, `pci_hp_del()`, `pci_hp_destroy()`, `pci_hp_deregister()`.
  - Convenience macros `pci_hp_register()` and `pci_hp_initialize()` inject `THIS_MODULE` and `KBUILD_MODNAME`.
  - ACPI-gated helpers under `CONFIG_ACPI`: `pciehp_is_native()`, `shpchp_is_native()`, `acpi_get_hp_hw_control_from_firmware()`, ejectability checks. Non-ACPI stubs default to permissive/native behavior.

- Dependencies:
  - Relies on `struct pci_slot`/`pci_slot_name()` from `linux/pci.h`.
  - Uses module infrastructure and optionally ACPI types/APIs.

- Integration role:
  - Sits between controller-specific hotplug drivers (PCIe hotplug, SHPC, ACPI-mediated implementations) and the common PCI hotplug core/userspace-visible slot model.
  - `hotplug_is_native()` centralizes the policy check for whether OS-native hotplug handling applies for a bridge.

- Risks:
  - The non-ACPI stub behavior returns “native” for `pciehp_is_native()`/`shpchp_is_native()`, so code paths may differ significantly by Kconfig even with identical source.
  - `reset_slot` is optional and exists partly to avoid secondary-bus-reset side effects; callers must not assume bus reset is always safe.

- Study notes:
  - This header is intentionally narrow: behavior lives in the hotplug core and controller drivers, while this file defines the handshake surface.
  - The distinction between initialization, add, delete, destroy, and deregister suggests separate object setup vs publication/teardown phases.
