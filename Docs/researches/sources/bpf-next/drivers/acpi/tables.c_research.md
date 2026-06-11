# Research: sources/bpf-next/drivers/acpi/tables.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/tables.c`
- Purpose: early ACPI table discovery, reservation, parsing helpers, APIC/MADT selection, and optional initrd/custom override installation.
- Important symbols/configuration: `initial_tables[]` caches early-discovered tables; `acpi_table_parse*()` helpers wrap ACPICA lookup plus typed subtable parsing; `check_multiple_madt()` honors `acpi_apic_instance`; early params `acpi_apic_instance`, `acpi_force_table_verification`, and `acpi_force_32bit_fadt_addr`; when `CONFIG_ACPI_TABLE_UPGRADE` is enabled, `acpi_table_upgrade()`, `acpi_table_initrd_override()`, and `acpi_table_initrd_scan()` manage initrd-supplied tables.
- Dependencies/integration: used during very early boot before normal device enumeration; depends on memblock/arch reservation, initrd or built-in initramfs access, ACPICA table core, security lockdown, and optional custom DSDT symbols.
- Risks/study notes: table override is explicitly taint-worthy and blocked under lockdown; override matching requires same signature/OEM IDs and strictly newer OEM revision; early checksum verification is configurable because mapping constraints can make strict validation expensive in early boot.
