# Research: sources/bpf-next/drivers/acpi/acpica/nsxfname.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsxfname.c`
- Purpose: public namespace-oriented APIs for handle lookup, pathname retrieval, object info collection, and dynamic method installation.
- Important symbols: `acpi_get_handle()`, `acpi_get_name()`, `acpi_get_object_info()`, `acpi_install_method()`, plus helper `acpi_ns_copy_device_id()`.
- Dependencies/integration: `acpi_get_object_info()` combines namespace metadata with results of standard control methods (`_HID`, `_UID`, `_CID`, `_CLS`, `_ADR`, `_sx_w`, `_sx_d`). `acpi_install_method()` parses raw AML from a DSDT/SSDT table header using parser helpers (`acpi_ps_peek_opcode`, `acpi_ps_get_next_package_end`, `acpi_ps_get_next_namestring`) and installs/replaces a namespace method object.
- Risks: `acpi_get_object_info()` allocates a packed variable-size buffer and manually lays out CID arrays plus strings; size/accounting must stay exact. `acpi_install_method()` trusts the supplied table buffer to contain a single control method and only lightly validates AML structure before copying raw AML bytes into a method object.
- Study notes: this file is where namespace metadata gets enriched into user-facing `acpi_device_info`. Method installation is effectively a runtime patch path for AML methods.
