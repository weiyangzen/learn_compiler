# Research: sources/bpf-next/drivers/acpi/event.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/event.c`
- Purpose: central ACPI event fanout layer, providing both in-kernel notifier delivery and optional generic netlink multicast to userspace.
- Important symbols/config: blocking notifier head `acpi_chain_head`; exported registration APIs; netlink family `acpi_event_genl_family` with one multicast group and one payload attribute carrying `struct acpi_genl_event`.
- Dependencies: blocking notifier API, genetlink/netlink when `CONFIG_NET`, `struct acpi_bus_event`.
- Integration role: other ACPI subsystems call `acpi_notifier_call_chain()` and/or `acpi_bus_generate_netlink_event()` to surface device-class/bus-id/type/data events.
- Risks: netlink path silently degrades to no-op without `CONFIG_NET`; event payload is small and fixed-shape, so consumers must know class/type conventions externally.
- Study notes: the file is infrastructure only; event production happens elsewhere, notably device-specific ACPI drivers.
