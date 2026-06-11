# Research: sources/bpf-next/include/acpi/processor.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/processor.h`
- Purpose: main Linux ACPI processor interface, modeling C/P/T-state data, processor objects, QoS/thermal integration, and the exported hooks across processor-related ACPI modules.
- Important symbols: core structs (`acpi_processor`, `acpi_processor_power`, `acpi_processor_performance`, `acpi_processor_throttling`, `acpi_psd_package`, `acpi_pct_register`), capability constants, per-CPU `processors`, and many subsystem entry points for performance, idle, throttling, thermal, CPPC, and CPU ID mapping.
- Dependencies/integration: ties ACPI to cpufreq, thermal, PM QoS, workqueues, SMP, and architecture ACPI hooks. Large portions are config-gated (`CONFIG_CPU_FREQ`, `CONFIG_ACPI_PROCESSOR_IDLE`, `CONFIG_ACPI_CPPC_LIB`, etc.) with inline fallbacks.
- Risks/study notes: this header mixes firmware data structures with runtime Linux state, so it is both ABI-facing and policy-facing. The packed register structs mirror ACPI objects directly, while the stubbed helpers illustrate how the processor subsystem degrades when optional kernel features are off.
