# Research: sources/bpf-next/drivers/acpi/acpica/utxface.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utxface.c`
Purpose: external ACPICA utility interface layer, exporting subsystem lifecycle, cache purging, `_OSI` list management, AML mutex access support, address-range checks, and `_PLD` decoding.

Important symbols/configuration: exported `acpi_terminate`, `acpi_purge_cached_objects`, `acpi_install_interface`, `acpi_remove_interface`, `acpi_install_interface_handler`, `acpi_update_interfaces`, `acpi_check_address_range`, `acpi_decode_pld_buffer`; some older/future APIs are under `ACPI_FUTURE_USAGE`.

Dependencies/integration: wraps internal helpers from `utmutex.c`, `utosi.c`, namespace/address-range code, cache objects, and PLD bitfield macros. Uses `ACPI_EXPORT_SYMBOL*` to publish interfaces to the kernel.

Risks: `_OSI` operations depend on caller-visible mutable global policy, so install/remove/update calls can change AML behavior after initialization. `acpi_decode_pld_buffer` trusts fixed `_PLD` DWord layouts and only validates minimum buffer length.

Study notes: `_PLD` decoding is a purely structural unpacker from bit-packed ACPI buffers into `struct acpi_pld_info`. This file is the main exported boundary for several internal utility subsystems.
