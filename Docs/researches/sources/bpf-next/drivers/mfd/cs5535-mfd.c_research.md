# Research: sources/bpf-next/drivers/mfd/cs5535-mfd.c

Source group: `group-002288-971aa0a8f785`
Grouped report: `Docs/researches/groups/group-002288-971aa0a8f785_research.md`

## `sources/bpf-next/drivers/mfd/cs5535-mfd.c`
Purpose: PCI MFD core for the CS5535/CS5536 southbridge ISA bridge. It exposes BAR-backed function blocks as child devices.

Important symbols/configuration:
- `enum cs5535_mfd_bars`: hardcoded BAR index contract from the chipset spec: SMB, GPIO, MFGPT, PMS, ACPI.
- `cs5535_mfd_resources[NR_BARS]`: global resource array filled from `pci_resource_start/end()`.
- `cs5535_mfd_cells[]`: standard child devices: `cs5535-smb`, `cs5535-gpio`, `cs5535-mfgpt`, `cs5535-pms`.
- `cs5535_olpc_mfd_cells[]`: OLPC-only ACPI-backed children: `olpc-xo1-pm-acpi`, `olpc-xo1-sci-acpi`.
- `cs5535_mfd_probe()`: enables PCI device, populates resource descriptors, requests `PMS_BAR`, registers standard MFD children, optionally requests `ACPI_BAR` and registers OLPC children.
- `cs5535_mfd_remove()`: removes children, releases requested BARs, disables the device.
- PCI binding via `cs5535_mfd_pci_tbl[]` for National/AMD device IDs and `module_pci_driver()`.

Dependencies/integration:
- Depends on PCI core, MFD core, and `machine_is_olpc()` from `<asm/olpc.h>`.
- Integration pattern is classic MFD: one PCI function owns the BARs and hands subranges to platform children.

Risks:
- `cs5535_mfd_resources` is static/global, so multiple devices would share the same resource storage; that is fine only if the platform assumption is effectively one device.
- Only `PMS_BAR` and conditional `ACPI_BAR` are explicitly requested; the other BARs are described to children without parent-side reservation in this file.
- The success log always prints `ARRAY_SIZE(cs5535_mfd_cells)` and does not include the optional OLPC children count.

Study notes:
- This is small but important glue: BAR enumeration and error unwinding are the main logic.
- Probe/remove symmetry is clean; follow the labels to understand the staged resource ownership model.
- The OLPC path is platform-specific augmentation rather than generic chipset support.
