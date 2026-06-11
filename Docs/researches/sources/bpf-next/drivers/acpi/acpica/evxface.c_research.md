# Research: sources/bpf-next/drivers/acpi/acpica/evxface.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evxface.c`
- Purpose: exported external ACPI event APIs, mainly notify handlers, SCI handlers, fixed event handlers, GPE handlers, and global lock operations.
- Important symbols/configuration: `acpi_install_notify_handler()`/`acpi_remove_notify_handler()` manage per-object and global notify lists under `ACPI_MTX_NAMESPACE`; `acpi_install_sci_handler()`/`acpi_remove_sci_handler()` manage `acpi_gbl_sci_handler_list` under both `ACPI_MTX_EVENTS` and `acpi_gbl_gpe_lock`; fixed-event APIs install handler state then enable/disable hardware; `acpi_ev_install_gpe_handler()` swaps a GPE from method/notify dispatch to handler/raw-handler dispatch while preserving prior metadata; exported global lock wrappers call interpreter-aware mutex helpers.
- Dependencies: namespace/object services (`acpi_ns_*`, `acpi_ut_*`), event mutexes, GPE internals (`acpi_ev_get_gpe_event_info`, `acpi_ev_add/remove_gpe_reference`, `acpi_ev_detect_gpe`), OS deferred-event drain (`acpi_os_wait_events_complete`).
- Integration role: public surface for drivers/OS code to hook ACPICA event machinery without touching internal lists directly.
- Risks: many paths release a mutex before waiting for deferred work, which is intentional but subtle; GPE handler installation mutates dispatch type and may disable an auto-enabled method-backed GPE; `acpi_remove_fixed_event_handler()` ignores the passed `handler` and always clears the slot after disabling.
- Study notes: good map of ACPICA locking policy: namespace handlers use `ACPI_MTX_NAMESPACE`, event registrations use `ACPI_MTX_EVENTS`, and hot GPE/SCI list mutation additionally takes `acpi_gbl_gpe_lock`.
