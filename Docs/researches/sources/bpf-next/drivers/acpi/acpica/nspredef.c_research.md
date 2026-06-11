# Research: sources/bpf-next/drivers/acpi/acpica/nspredef.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nspredef.c`
- Purpose: validates return values of predefined methods/objects against ACPI spec and dispatches repair logic.
- Important symbols: `acpi_ns_check_return_value`, `acpi_ns_check_object_type`; static helpers `acpi_ns_check_reference`, `acpi_ns_get_bitmapped_type`.
- Dependencies: predefined tables from `acpredef.h`, package checker, simple/complex repair helpers, warning macros.
- Integration role: post-evaluation validation stage in `nseval.c` for firmware-facing predefined names.
- Risks: only predefined names are checked; invalid return objects can be silently repaired and future warnings suppressed by `ANOBJ_EVALUATED`; unsupported return descriptor types map to generic operand-type failures.
- Study notes: bitmapped return types allow multi-type expectations; reference returns are only valid for named references; complex repairs run after type/package validation.
