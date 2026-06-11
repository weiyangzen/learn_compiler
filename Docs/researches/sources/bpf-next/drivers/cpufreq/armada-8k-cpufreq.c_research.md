# Research: sources/bpf-next/drivers/cpufreq/armada-8k-cpufreq.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/armada-8k-cpufreq.c`
Purpose: simple init-time OPP population for Armada 8K CPUs, again delegating runtime handling to `cpufreq-dt`.

- Important symbols: `opps_div[] = {1,2,3,4}` defines supported dividers; `struct freq_table` caches per-cluster OPPs for later removal; `armada_8k_get_sharing_cpus()` groups CPUs by shared clock object.
- Core flow: locate a compatible CPU clock node, iterate possible CPUs, get current CPU clock, create OPPs at integer divisors of the nominal clock, mark sharing CPUs in the OPP layer, then register a `cpufreq-dt` platform device.
- Dependencies: clocks, OF, OPP, cpumask utilities, platform devices.
- Integration role: OPP/bootstrap helper for generic DT cpufreq.
- Risks:
  - OPPs are synthesized from current clock rate, so correctness depends on boot clock representing the nominal maximum.
  - Resource ownership is manual; partial OPP creation failures unwind through `armada_8k_cpufreq_free_table()`.
- Study notes: unlike Armada 37xx, this file does not touch voltage or device registers directly; it only materializes an OPP table and cluster sharing map.
