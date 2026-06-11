# Research: sources/bpf-next/drivers/pnp/pnpacpi/pnpacpi.h

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpacpi/pnpacpi.h`
Purpose: local header for the ACPI PnP backend. It declares the parser and encoder entry points used by `core.c`: allocated-resource parsing, option parsing, resource-template building, and resource encoding. Integration role: boundary between policy (`core.c`) and ACPI resource translation (`rsparser.c`).
