# Research: sources/bpf-next/tools/power/cpupower/lib/acpi_cppc.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/acpi_cppc.h`
Purpose: public enum/API declaration for ACPI CPPC data access.

Important symbols/configuration: `enum acpi_cppc_value` enumerates readable files; `acpi_cppc_get_data()` is the sole public function.

Dependencies: none beyond standard inclusion.

Integration role: small library surface for CPPC-aware callers.

Risks/study notes: API is intentionally narrow and lossy because it returns only `unsigned long`.
