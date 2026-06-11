# Research: sources/bpf-next/drivers/acpi/acpica/evsci.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evsci.c`
- Purpose: low-level SCI/GPE interrupt entrypoints for ACPICA when `!ACPI_REDUCED_HARDWARE`; bridges the OS-installed SCI interrupt into fixed-event, GPE, and host SCI handler dispatch.
- Important symbols: `acpi_ev_sci_dispatch()` walks `acpi_gbl_sci_handler_list` under `acpi_gbl_gpe_lock`; `acpi_ev_sci_xrupt_handler()` is the installed SCI ISR and calls `acpi_ev_fixed_event_detect()`, `acpi_ev_gpe_detect()`, and then host SCI callbacks; `acpi_ev_gpe_xrupt_handler()` is a GPE-only ISR; `acpi_ev_install_sci_handler()`/`acpi_ev_remove_all_sci_handlers()` install/remove the OS interrupt handler using `acpi_gbl_FADT.sci_interrupt`.
- Dependencies: OS services (`acpi_os_install_interrupt_handler`, locks), global event state (`acpi_gbl_gpe_xrupt_list_head`, `acpi_gbl_sci_handler_list`), and fixed/GPE detection helpers from `acevents`.
- Integration role: central interrupt fanout for ACPI events; external registration APIs in `evxface.c` populate the SCI handler list that this file dispatches.
- Risks: callbacks run while holding the GPE spinlock and at interrupt level, so handler latency/reentrancy are critical; `int_status |= ...` accumulates handler bits and assumes all handlers use ACPICA interrupt return conventions.
- Study notes: this file is mostly about ordering and lifetime guarantees from ACPICA init/shutdown; read it together with SCI handler registration in `evxface.c`.
