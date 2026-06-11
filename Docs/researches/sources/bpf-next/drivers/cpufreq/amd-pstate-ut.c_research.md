# Research: sources/bpf-next/drivers/cpufreq/amd-pstate-ut.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/amd-pstate-ut.c`
Purpose: loadable unit-test module for `amd-pstate`, intended to validate firmware/CPPC presence, driver enablement, perf/frequency invariants, EPP sysfs behavior, mode transitions, and live attribute visibility.

- Important symbols: `test_list` module param filters named tests; `amd_pstate_ut_cases[]` is the ordered manifest of tests; `get_shared_mem()` switches expectations between MSR-backed CPPC and shared-memory CPPC; `amd_pstate_set_mode()` wraps `amd_pstate_update_status()`.
- Test coverage:
  - `amd_pstate_ut_acpi_cpc_valid()` checks `_CPC` presence via `acpi_cpc_valid()`.
  - `amd_pstate_ut_check_enabled()` verifies `MSR_AMD_CPPC_ENABLE` on MSR platforms.
  - `amd_pstate_ut_check_perf()` compares hardware/ACPI perf caps against cached `cpudata->perf` and enforces ordering constraints.
  - `amd_pstate_ut_check_freq()` validates `policy`/`cpudata` frequency relationships and boost assumptions.
  - `amd_pstate_ut_epp()` exercises `store/show_energy_performance_preference()` across raw `0..255` and named strings.
  - `amd_pstate_ut_check_driver()` walks all mode transitions.
  - `amd_pstate_ut_check_freq_attrs()` verifies exported `freq_attr` arrays independently of driver visibility callbacks.
- Dependencies: cpufreq policy acquisition, ACPI CPPC helpers, AMD MSRs, and multiple exported interfaces from `amd-pstate.c`/`amd-pstate.h`.
- Integration role: regression harness for the runtime driver; it probes public driver behavior rather than private internals except via `policy->driver_data`.
- Risks: tests mutate global driver mode and EPP state, so correctness depends on restoration paths; `check_freq()` treats lack of boost support as failure; tests only inspect online CPUs.
- Study notes: the attr-visibility test is useful because it derives expectations from mode/feature state rather than reusing the driver’s own visibility functions.
