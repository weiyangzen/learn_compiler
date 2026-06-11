# Research: sources/bpf-next/drivers/acpi/acpica/nsobject.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsobject.c`
- Purpose: attach/detach namespace node values and per-node handler-associated data objects.
- Important symbols: `acpi_ns_attach_object`, `acpi_ns_detach_object`, `acpi_ns_get_attached_object`, `acpi_ns_get_secondary_object`, `acpi_ns_attach_data`, `acpi_ns_detach_data`, `acpi_ns_get_attached_data`.
- Dependencies: descriptor typing, reference-count helpers, address-range removal, namespace node/object layouts.
- Integration role: core bridge between namespace nodes and operand objects used throughout evaluation, loading, and cleanup.
- Risks: object chains can mix primary objects, secondary descriptors, and local-data attachments, so list handling is delicate; detaching resets node type to `ACPI_TYPE_ANY`; method AML buffers may be freed if node owns allocated AML.
- Study notes: attaching a namespace node may alias that node’s attached object rather than the node itself; local data attachments are keyed by handler and appended after normal objects.
