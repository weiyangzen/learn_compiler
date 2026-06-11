# Research: sources/bpf-next/drivers/xen/xen-pciback/conf_space_header.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/conf_space_header.c`
- Purpose: defines header-level config-space overlays for standard/bridge PCI headers, including command register virtualization, BAR/ROM shadowing, vendor/device IDs, IRQ line, and BIST behavior.
- Important symbols/configuration: `struct pci_cmd_info` caches guest-visible command bits; `struct pci_bar_info` stores current BAR value vs “length probe” value; `PCI_COMMAND_GUEST` enumerates bits guests may control in permissive mode.
- Dependencies/integration: uses real PCI core helpers (`pci_enable_device`, `pci_set_master`, `pci_set_mwi`, `pci_intx`) and installs field sets via `xen_pcibk_config_add_fields()`.
- Risks: BAR virtualization is essential for safe passthrough. The guest is allowed to probe BAR sizes by writing all ones, but ordinary resource reprogramming is blocked except for explicit restoration of the original value. Command-register writes also change real device state, so masking mistakes would be high impact.
- Study notes: `command_write()` is the behavioral center: it toggles device enable, bus mastering, MWI, and optionally INTx based on the cached guest-visible command register, while only forwarding a limited subset to real hardware in permissive mode.
