# Research: sources/bpf-next/drivers/acpi/acpica/uteval.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/uteval.c`
Purpose: evaluate namespace objects/methods and enforce expected return types for common internal call sites. Key symbols: `acpi_ut_evaluate_object`, `acpi_ut_evaluate_numeric_object`, `acpi_ut_execute_STA`, `acpi_ut_execute_power_methods`. Dependencies: `acpi_ns_evaluate`, operand type names, method-error logging, object reference removal, interpreter slack global. Integration role: small typed-evaluation layer used by higher-level device/power/ID helpers. Risks/study notes: unexpected returns may be silently discarded when interpreter slack is enabled and no return was expected; `_STA` absence is normalized to “device present” per spec; callers must respect returned object ownership.
