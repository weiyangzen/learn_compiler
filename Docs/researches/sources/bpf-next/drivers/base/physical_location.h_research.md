# Research: sources/bpf-next/drivers/base/physical_location.h

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/physical_location.h`
- Purpose: thin interface layer for physical-location support, compiled out cleanly when ACPI is disabled.
- Important symbols/config: `dev_add_physical_location()` declaration and `dev_attr_physical_location_group`; `#ifdef CONFIG_ACPI` provides either real declarations or inert stubs.
- Dependencies/integration: callers can unconditionally reference the API and attribute group without sprinkling their own `#ifdef CONFIG_ACPI`.
- Risks: the non-ACPI stub defines an empty attribute group, so code must still avoid assuming data was populated.
- Study notes: this header is an example of driver-core feature gating via zero-cost stubs.
