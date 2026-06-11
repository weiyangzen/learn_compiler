# Research: sources/bpf-next/drivers/cpufreq/amd-pstate.h

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/amd-pstate.h`
Purpose: shared internal header defining AMD P-State per-CPU state, cached perf representation, public mode enum, and exported helper prototypes.

- Important symbols:
  - `union perf_cached` packs performance fields into a `u64` for cheap `READ_ONCE`/`WRITE_ONCE` copies.
  - `struct amd_cpudata` is the driver’s main per-policy/per-CPU object, containing QoS requests, cached CPPC request MSRs, perf/frequency caches, preferred-core state, EPP state, notifier/profile handles, and suspend flags.
  - `enum amd_pstate_mode` defines `UNDEFINED`, `DISABLE`, `PASSIVE`, `ACTIVE`, `GUIDED`.
- Dependencies: `pm_qos`, `platform_profile`, cpufreq policy types, and platform-profile enums.
- Integration role: contract between `amd-pstate.c` and `amd-pstate-ut.c`; exported prototypes expose mode management, EPP sysfs handlers, dynamic EPP teardown, and current attr lookup.
- Risks: comments mention `@epp_cached` in `amd_cpudata`, but the visible struct stores EPP state via `cppc_req_cached` and flags instead; readers should trust the actual fields over stale comments.
- Study notes: `perf_cached` intentionally separates `highest_perf` from `prefcore_ranking`; that split explains several “why doesn’t highest_perf match firmware?” checks in the unit tests.
