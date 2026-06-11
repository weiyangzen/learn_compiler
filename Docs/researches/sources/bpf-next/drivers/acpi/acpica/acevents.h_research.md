# Research: sources/bpf-next/drivers/acpi/acpica/acevents.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acevents.h`
- Purpose: declarations for ACPICA fixed events, GPEs, SCI handling, global lock, notify queueing, and op-region handler plumbing.
- Important symbols/config: `ACPI_GPE_IS_POLLING_NEEDED()` macro gated by `ACPI_USE_GPE_POLLING`; event/GPE APIs `acpi_ev_*`; hardware-dependent stubs gated with `ACPI_HW_DEPENDENT_RETURN_*`.
- Dependencies: namespace nodes, GPE/event structs from `aclocal.h`, region/address-space types, owner IDs.
- Integration role: central contract for event initialization, GPE block creation, handler installation, region attach/detach, SCI dispatch, and `_REG` execution.
- Risks: compile-time hardware reduction changes available behavior; GPE state machines depend on small flag fields and runtime counts, which are easy to mis-handle.
- Study notes: separate it mentally into four areas: fixed events, GPE lifecycle, address-space handlers, and SCI/global-lock management.
