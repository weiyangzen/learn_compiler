# Research: sources/bpf-next/include/linux/adxl.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/adxl.h`
- Purpose: address translation decode API via ACPI DSM.
- Important symbols/configuration: only two exported functions, `adxl_get_component_names()` and `adxl_decode()`.
- Dependencies/integration: hidden implementation likely interacts with ACPI DSM machinery, but only the public decode surface is visible here.
- Risks: none visible beyond opaque ownership of returned component-name array and decode conventions.
- Study notes: this header is intentionally minimal; useful questions are what component order and value semantics `adxl_decode()` uses, but that is not visible here.
