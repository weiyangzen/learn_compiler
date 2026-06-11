# Research: sources/bpf-next/include/acpi/proc_cap_intel.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/proc_cap_intel.h`
- Purpose: Intel-specific processor capability bit definitions for firmware/OSPM power-management negotiation.
- Important symbols: individual capability bits such as `ACPI_PROC_CAP_P_FFH`, `ACPI_PROC_CAP_COLLAB_PROC_PERF`, plus composite masks like `ACPI_PROC_CAP_EST_CAPABILITY_SMP`.
- Dependencies/integration: data-only header likely consumed by processor `_PDC` or vendor capability advertisement code.
- Risks/study notes: these are protocol bits, so correctness is semantic rather than structural. Composite masks reveal expected capability bundles for certain coordination modes.
