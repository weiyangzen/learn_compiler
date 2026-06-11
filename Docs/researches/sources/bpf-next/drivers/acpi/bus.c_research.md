# Research: sources/bpf-next/drivers/acpi/bus.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/bus.c`
- Core ACPI bus implementation: status evaluation, private-data attachment, `_OSC` negotiation, ACPI/OF matching, device notify plumbing, bus registration, and global ACPI initialization sequencing.
- Key symbols include `acpi_bus_get_status*()`, `_OSC` helpers (`acpi_eval_osc()`, `acpi_run_osc()`, `acpi_osc_handshake()`), match helpers (`acpi_companion_match()`, `acpi_match_device()`, `acpi_device_get_match_data()`), notify handlers, and init entry points (`acpi_early_init()`, `acpi_subsystem_init()`, `acpi_init()`).
- Integration/risk notes: this file is the hub for many later ACPI drivers, exporting `acpi_root_dir`/`acpi_kobj` and platform capability booleans; ordering is critical around table load, EC setup, `_OSC`, and bus registration, while failures in `_OSC` or device-status sanitization quietly reduce functionality rather than hard-failing the bus.
