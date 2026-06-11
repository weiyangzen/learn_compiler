# Research: sources/bpf-next/drivers/acpi/processor_perflib.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_perflib.c`
- Purpose: ACPI performance-state support library, combining `_PPC` platform limits with x86 `_PCT`/`_PSS`/`_PSD` parsing and cpufreq QoS integration.
- Important symbols/configuration: module param `ignore_ppc`; `_PPC` flow is centered on `acpi_processor_get_platform_limit()` and `acpi_processor_ppc_has_changed()`; x86 performance parsing uses `acpi_processor_get_performance_control()`, `acpi_processor_get_performance_states()`, and exported `acpi_processor_get_performance_info()`.
- Dependencies: cpufreq policy/QoS APIs, ACPICA method evaluation, x86 MSRs for AMD frequency fixups, and per-CPU `processors` state.
- Integration role: mediates firmware performance constraints into cpufreq, and prepares shared-domain information (`_PSD`) before processor performance drivers fully register.
- Risks: `_PSS` validation compacts valid entries over invalid ones in-place, which preserves availability but can silently reorder/trim firmware data; `acpi_processor_notify_smm()` uses static `is_done` state without visible locking.
- Study notes: the file splits generic `_PPC` handling from `CONFIG_X86`-gated P-state control; `acpi_processor_preregister_performance()` temporarily assigns `pr->performance` just long enough to parse `_PSD` and shared masks, then clears it again.
