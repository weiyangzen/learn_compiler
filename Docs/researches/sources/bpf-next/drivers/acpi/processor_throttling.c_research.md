# Research: sources/bpf-next/drivers/acpi/processor_throttling.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_throttling.c`
- Purpose: implements ACPI T-state throttling via `_PTC`/`_TSS`/`_TPC`/`_TSD` when available, with FADT duty-cycle fallback otherwise.
- Important symbols/configuration: module param `ignore_tpc`; `acpi_processor_get_throttling_info()` chooses PTC vs FADT backend and initializes coordination; `__acpi_processor_set_throttling()` applies coordinated changes across shared CPUs.
- Dependencies: ACPICA control/status methods, cpumasks and CPU hotplug state, I/O port or fixed-hardware register access, x86 MSR helpers, and processor limit state.
- Integration role: supplies throttling state for thermal control and ACPI notify paths, including platform-limit reevaluation through `_TPC`.
- Risks: in the coordinated `SW_ALL/HW_ALL` path, the loop calls `call_on_cpu(pr->id, ...)` for every affected CPU instead of `call_on_cpu(i, ...)`, so writes appear to execute on the initiating CPU only; `acpi_get_throttling_value()` accepts `state == state_count`, which can index one past the valid `states_tss` array.
- Study notes: coordination metadata comes from `_TSD`; if parsing fails for any CPU, the code falls back to per-CPU maps and `DOMAIN_COORD_TYPE_SW_ALL`.
