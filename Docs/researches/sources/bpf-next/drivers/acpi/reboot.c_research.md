# Research: sources/bpf-next/drivers/acpi/reboot.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/reboot.c`
- Purpose: ACPI-based reboot path using the FADT reset register.
- Important symbols: `acpi_reboot()` chooses PCI config vs system memory/I/O reset handling; `acpi_pci_reboot()` performs bus-0 config-space reset writes when `CONFIG_PCI` is enabled.
- Dependencies: FADT global data, optional PCI core, `acpi_reset()`, and `mdelay()`.
- Integration role: fallback/alternate reboot mechanism driven by firmware reset-register metadata.
- Risks: only PCI config, system memory, and system I/O address spaces are handled; unsupported spaces are ignored after the switch. A fixed 15 ms delay is used to avoid racing later reboot mechanisms.
- Study notes: the implementation explicitly ignores FADT bit-width/offset fields because common firmware behavior does too.
