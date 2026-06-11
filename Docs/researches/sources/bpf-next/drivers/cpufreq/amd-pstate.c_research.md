# Research: sources/bpf-next/drivers/cpufreq/amd-pstate.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/amd-pstate.c`
Purpose: full AMD CPPC-based cpufreq driver supporting passive, active/EPP, and guided modes, with MSR and shared-memory backends selected at runtime.

- Core state/config: `cppc_state` tracks mode; `current_pstate_driver` points to either `amd_pstate_driver` or `amd_pstate_epp_driver`; `amd_pstate_prefcore` and `dynamic_epp` are global feature toggles; early params `amd_pstate=`, `amd_prefcore=`, `amd_dynamic_epp=` configure boot behavior.
- Key abstractions:
  - Static-call backends (`amd_pstate_cppc_enable`, `amd_pstate_init_perf`, `amd_pstate_update_perf`, `amd_pstate_get_epp`, `amd_pstate_set_epp`) let the same logic run over MSR or ACPI shared-memory transport.
  - `freq_to_perf()` / `perf_to_freq()` encode the driver’s perf<->kHz mapping around `nominal_freq`.
  - `amd_pstate_update_min_max_limit()` caches policy bounds into `perf.min_limit_perf` / `max_limit_perf`.
- Sysfs/exported interfaces:
  - Global sysfs group `amd_pstate/{status,prefcore,dynamic_epp}`.
  - Per-policy attrs assembled dynamically by `get_freq_attrs()` from `amd_pstate_attr_visibility[]`.
  - Exported APIs used by tests/module peers: `amd_pstate_get_mode_string()`, `amd_pstate_get_status()`, `amd_pstate_update_status()`, `store/show_energy_performance_preference()`, `amd_pstate_clear_dynamic_epp()`, `amd_pstate_get_current_attrs()`.
- Integration role:
  - Registers with cpufreq as `amd-pstate` or `amd-pstate-epp`.
  - Uses ACPI `_CPC`, x86 CPPC/CPB features, scheduler ITMT hooks for preferred cores, power-supply notifications, and platform-profile registration for dynamic EPP.
  - On non-MSR platforms updates ACPI autonomous selection via `cppc_set_auto_sel()`.
- Mode switching: `mode_state_machine[][]` defines legal transitions between disable/passive/active/guided; some transitions fully unregister/re-register the cpufreq driver, others only toggle backend behavior.
- Risks:
  - Global mutable state plus driver re-registration makes mode transitions sensitive to partial failures.
  - Attribute visibility depends on both feature detection and mode; stale state would surface as wrong sysfs ABI.
  - Several restore/cleanup paths are best-effort, e.g. resetting BIOS min/floor perf on exit/suspend/offline.
  - `dynamic_epp_store()` reinitializes the whole driver to toggle behavior.
- Study notes: this file mixes three concerns in one place: transport abstraction, cpufreq policy logic, and user-facing sysfs/mode orchestration. Following `amd_pstate_cpu_init()` and `amd_pstate_epp_cpu_init()` side-by-side is the fastest way to understand passive vs active behavior.
