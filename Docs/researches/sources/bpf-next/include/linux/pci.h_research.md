# Research: sources/bpf-next/include/linux/pci.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pci.h`
Core kernel PCI API header. It defines the main object model (`struct pci_dev`, `struct pci_bus`, `struct pci_host_bridge`, `struct pci_driver`, `struct pci_ops`, `struct pci_error_handlers`), resource numbering, capability helpers, driver-registration macros, config-space accessors, MSI/MSI-X APIs, power-management/reset APIs, hotplug hooks, SR-IOV hooks, fixup declaration macros, and many `CONFIG_*`-gated stubs.

- Important symbols/configuration:
  - Resource layout constants: `PCI_STD_RESOURCES`..`PCI_NUM_RESOURCES`, bridge window macros, `DEVICE_COUNT_RESOURCE`.
  - State/typing enums: `pci_power_t`, `pci_channel_state_t`, `pcie_reset_state_t`, `pci_dev_flags_t`, `pci_bus_flags_t`, `pci_bus_speed`, `pcie_link_width`, `pci_ers_result_t`.
  - Major data structures:
    - `struct pci_dev`: per-function state, capability offsets, power/link flags, resources, MSI state, optional feature blocks under `CONFIG_PCIE*`, `CONFIG_PCI_*`.
    - `struct pci_bus`: hierarchy, routed resources, bus numbering, ops, bridge/device embedding.
    - `struct pci_host_bridge`: root-bus controller object plus policy flags and arch callbacks.
    - `struct pci_driver`: match table plus lifecycle callbacks.
  - Registration and matching macros: `PCI_DEVICE`, `PCI_DEVICE_SUB`, `PCI_DEVICE_CLASS`, `PCI_VDEVICE`, `pci_register_driver`, `module_pci_driver`, `builtin_pci_driver`.
  - Fixup ABI: `struct pci_fixup`, `enum pci_fixup_pass`, `DECLARE_PCI_FIXUP_*`; these place descriptors in linker sections and are ABI/tooling-relevant.
  - Heavy compile-time feature partitioning via `CONFIG_PCI`, `CONFIG_PCI_MSI`, `CONFIG_PCI_IOV`, `CONFIG_PCIEASPM`, `CONFIG_PCIE_PTM`, `CONFIG_ACPI`, `CONFIG_OF`, etc., with real APIs when enabled and inline fallbacks otherwise.

- Dependencies:
  - Pulls in broad kernel infrastructure: device model, resources, IRQ/MSI, DMA, kobject/sysfs, I/O mapping, ACPI/OF-facing types, and UAPI PCI constants from `uapi/linux/pci.h`.
  - Depends on `include/linux/pci_ids.h` for shared vendor/device/class identifiers.
  - Includes `asm/pci.h` at the end for arch-specific overrides/extensions.

- Integration role:
  - This is the central contract between PCI core, architecture code, bus enumeration, hotplug, power management, error recovery, and individual PCI drivers.
  - Consumers use it both as a type definition boundary and as a feature-dispatch surface controlled by Kconfig.

- Risks:
  - `struct pci_dev`/`struct pci_bus` layout is large and Kconfig-sensitive; out-of-tree code that assumes field presence/order is fragile.
  - Many helpers silently degrade to stubs under disabled `CONFIG_*`; callers must understand whether “success”, `-ENOSYS`, or `false` is the fallback.
  - Fixup macros are linker-section based and have special handling for `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS` and `CONFIG_LTO_CLANG`; toolchain/relocation changes can break discovery.
  - Concurrency matters: some helpers explicitly lock (`pcie_capability_clear_and_set_word()` special-cases registers); others expose raw state that is only safe with PCI core locking conventions.

- Study notes:
  - Read this header as the PCI subsystem index: object model first, then accessors/lifecycle, then optional subsystems.
  - The inline helpers reveal intended invariants, e.g. root-bus detection uses `parent`, not `self == NULL`; VF/PF normalization goes through `pci_physfn()`.
  - The `#ifdef CONFIG_PCI` split is important for understanding what generic drivers may assume at compile time.
