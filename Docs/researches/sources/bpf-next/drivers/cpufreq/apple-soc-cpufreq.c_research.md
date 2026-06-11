# Research: sources/bpf-next/drivers/cpufreq/apple-soc-cpufreq.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/apple-soc-cpufreq.c`
Purpose: cpufreq driver for Apple SoC CPU clusters, programming cluster DVFS registers and deriving the frequency table from the OPP framework.

- Important symbols/config:
  - Register layout constants for command/status/PLL blocks.
  - `struct apple_soc_cpufreq_info` parameterizes SoC-specific pstate field placement; matched from OF compatibles such as `apple,t8103-cluster-cpufreq`.
  - `struct apple_cpu_priv` stores mapped register base and selected SoC descriptor.
- Core flow:
  - `apple_soc_cpufreq_find_cluster()` resolves the performance-domain phandle, selects SoC layout, and maps MMIO.
  - `apple_soc_cpufreq_init()` adds the OPP table, marks CPUs as shared, builds a cpufreq table, and stores each OPP level in `freq_table[i].driver_data` as the hardware pstate.
  - `apple_soc_cpufreq_set_target()` waits for `BUSY` clear and writes PS fields plus `SET`.
- Dependencies: OF/performance-domain bindings, OPP framework, cpufreq core, MMIO polling helpers.
- Integration role: standard cpufreq driver with fast-switch and EM registration via OPP; designed around cluster-shared policies.
- Risks:
  - Fallback path in `apple_soc_cpufreq_set_target()` caps `index` against `max_pstate`, but the code probably meant to cap `pstate`; as written it can mismatch table index vs hardware pstate.
  - Error paths remove “all dynamic OPPs” even though the table came from OF, so readers should inspect broader OPP semantics before assuming this is harmless.
- Study notes: the driver treats OPP “level” as the authoritative hardware pstate, not the array position.
