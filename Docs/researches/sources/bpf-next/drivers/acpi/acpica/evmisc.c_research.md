# Research: sources/bpf-next/drivers/acpi/acpica/evmisc.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evmisc.c`
- Purpose: miscellaneous event support: notify-object filtering, queued notify dispatch, and event-subsystem termination.
- Important symbols: `acpi_ev_is_notify_object`, `acpi_ev_queue_notify_request`, static `acpi_ev_notify_dispatch`, `acpi_ev_terminate`.
- Dependencies: namespace attached objects for local notify lists, global notify handler tables, OS async execution, GPE-list walkers, fixed-event/GPE disable paths, SCI/global-lock teardown.
- Integration role: converts `Notify()` requests into asynchronous work items that first invoke global notify handlers and then chained local handlers; termination shuts down fixed events, GPEs, SCI handlers, and global-lock infrastructure.
- Risks: notify requests are silently ignored when no handler exists. `acpi_ev_terminate` is best-effort and logs failures without aborting teardown, so partial shutdown is possible.
- Study notes: notification dispatch is intentionally asynchronous to avoid running notify handlers inline where they may themselves execute AML.
