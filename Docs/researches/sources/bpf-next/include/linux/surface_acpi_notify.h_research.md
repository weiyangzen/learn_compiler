# Research: sources/bpf-next/include/linux/surface_acpi_notify.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/surface_acpi_notify.h`
Purpose: public interface to the Surface ACPI Notify driver for discrete-GPU related ACPI event forwarding. Important symbols/config: `struct san_dgpu_event` payload layout and notifier/client registration functions `san_client_link()`, `san_dgpu_notifier_register()`, `san_dgpu_notifier_unregister()`. Dependencies/integration: uses Linux notifier chains and device linkage. Risks/study notes: the header describes payload structure but not ownership/lifetime rules, so event consumers should assume data is transient unless implementation guarantees otherwise.
