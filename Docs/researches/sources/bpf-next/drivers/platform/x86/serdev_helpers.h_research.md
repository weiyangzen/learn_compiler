# Research: sources/bpf-next/drivers/platform/x86/serdev_helpers.h

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/serdev_helpers.h`
- Purpose: header-only helpers for platform/x86 code that needs to locate a serdev controller when ACPI UART enumeration is broken and a quirk only created the controller side.
- Important symbols/configuration: `get_serdev_controller_from_parent()` walks a fixed child-name path `host -> uart-ctrl -> port -> serdev-ctrl`; `get_serdev_controller()` finds the ACPI UART device by HID/UID first, then resolves the physical node and delegates to the parent walker.
- Dependencies/integration: uses ACPI device lookup, generic device-tree-like child lookup by name, and reference counting with `get_device()` / `put_device()`.
- Risks: the child-name walk is topology- and naming-convention-dependent; failures are logged loudly and return `ERR_PTR`; callers must understand ownership of returned refs.
- Study notes: this is glue for quirk paths, not a full driver. The comments explain the intended call chain clearly.
