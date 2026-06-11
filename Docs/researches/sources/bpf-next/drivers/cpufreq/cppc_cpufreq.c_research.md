# Research: sources/bpf-next/drivers/cpufreq/cppc_cpufreq.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/cppc_cpufreq.c`
Purpose: generic ACPI CPPC cpufreq driver for any platform exposing `_CPC`, with optional frequency-invariance support and optional energy-model registration.

- Important symbols/config:
  - `struct cppc_cpudata` comes from ACPI helpers and holds perf caps/controls plus shared CPU map.
  - `cppc_cpufreq_set_target()` / `cppc_cpufreq_fast_switch()` translate kHz to CPPC perf values and call `cppc_set_perf()`.
  - Optional `CONFIG_ACPI_CPPC_CPUFREQ_FIE` block implements frequency invariance using CPPC feedback counters and scheduler topology hooks.
- Sysfs ABI: extra attrs `freqdomain_cpus`, `auto_select`, `auto_act_window`, `energy_performance_preference_val`, `perf_limited`.
- Dependencies: ACPI CPPC helper layer, cpufreq core, scheduler/topology hooks, optional ARM64 energy model support.
- Integration role:
  - Generic backend for CPPC-based systems, contrasting with `amd-pstate` which is AMD-specific and more feature-rich.
  - If CPUs share a CPPC domain, policy sharing comes from `_PSD`/`acpi_get_psd_map()`.
  - On ARM64, `populate_efficiency_class()` can install synthetic EM callbacks keyed to MADT efficiency classes.
- Risks:
  - FIE behavior diverges when CPPC perf counters live in PCC: it must defer reads out of hardirq context.
  - `policy->cur` is partly synthetic and may fall back to desired perf when counters are invalid or stale.
  - `store_auto_select()` mutates both autonomous-selection state and perf bounds; rollback is partial but present.
- Study notes: the file is easiest to read in layers: basic cpufreq path first, then FIE, then ARM64 EM support.
