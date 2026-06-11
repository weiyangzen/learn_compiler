# Research: sources/bpf-next/drivers/acpi/acpica/evxfgpe.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evxfgpe.c`
- Purpose: exported ACPICA APIs for General Purpose Events: initialization, per-GPE enable/disable/state queries, wake configuration, block install/remove, and whole-system GPE toggles.
- Important symbols/configuration: `acpi_update_all_gpes()` finalizes GPE initialization once and may immediately poll pending edge-triggered GPEs; `acpi_enable_gpe()`/`acpi_disable_gpe()` manipulate runtime references, not raw hardware bits; `acpi_set_gpe()` bypasses refcounting for polling-mode style control; wake helpers set `ACPI_GPE_CAN_WAKE`, maintain implicit notify lists, and manipulate `enable_for_wake`; `acpi_install_gpe_block()` creates a user-installed GPE block and attaches it to a device object.
- Dependencies: GPE lookup/walk/create/delete helpers, `acpi_gbl_gpe_lock`, namespace attach/validate helpers, hardware bulk helpers like `acpi_hw_disable_all_gpes()` and `acpi_hw_enable_all_*_gpes()`.
- Integration role: public GPE management API between ACPICA core and host/device drivers, especially for wake configuration and driver-owned GPE blocks.
- Risks: implicit notify setup mutates dispatch type when no handler/method exists; several APIs assume callers understand distinction between runtime enable, wake mask, hardware disable, and raw polling transitions; `acpi_remove_gpe_block()` returns early with `AE_NULL_OBJECT` while still under namespace mutex in the shown code, which is a lock-handling detail worth checking in full context.
- Study notes: reference counting is the main semantic boundary; only `acpi_set_gpe()` intentionally bypasses it. Read together with handler install/remove logic in `evxface.c`.
