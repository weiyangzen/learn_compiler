# Research: sources/bpf-next/drivers/acpi/acpica/evevent.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evevent.c`
- Purpose: top-level fixed-event and event-subsystem initialization, SCI/global-lock installation, and fixed-event detection/dispatch.
- Important symbols: `acpi_ev_initialize_events`, `acpi_ev_install_xrupt_handlers`, static `acpi_ev_fixed_event_initialize`, `acpi_ev_fixed_event_dispatch`, `acpi_ev_fixed_event_detect`, `acpi_any_fixed_event_status_set`.
- Configuration: whole file is excluded by `!ACPI_REDUCED_HARDWARE`; fixed-event setup depends on global tables like `acpi_gbl_fixed_event_info` and `acpi_gbl_fixed_event_handlers`.
- Dependencies: hardware register helpers (`acpi_hw_register_read`, `acpi_write_bit_register`), GPE init, SCI install, and global-lock handler init.
- Integration role: initializes fixed events before enabling SCI so interrupts cannot arrive before handler infrastructure exists; runtime dispatch clears status bits and forwards to installed handlers or disables unhandled events.
- Risks: missing fixed-event handlers cause the event to be disabled permanently to stop interrupt storms. Initialization errors propagate, but detection reads status/enable registers opportunistically and ignores failure by returning “not handled.”
- Study notes: fixed events are much simpler than GPEs: one global handler slot per event, explicit enable/status bits, and no namespace-driven dispatch.
