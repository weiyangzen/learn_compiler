# Research: sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt.h

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt.h`
- Purpose: tiny shared header exposing the common Siemens battery probe/remove helpers.
- Important symbols/configuration: two function declarations taking `struct platform_device *` and optional `struct gpiod_lookup_table *`.
- Dependencies/integration: included by the three hardware-specific battery frontend modules.
- Risks: none; it is a narrow interface.
- Study notes: this confirms the intended layering: adapters only supply lookup tables and call into the common core.
