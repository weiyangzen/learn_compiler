# Research: sources/bpf-next/kernel/sched/topology.c

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/topology.c`
- Purpose: constructs, updates, debugs, and tears down scheduler topology: sched domains, groups, root domains, NUMA masks, asym-capacity data, and EAS perf domains.
- Important symbols/configuration:
  - Global synchronization: `sched_domains_mutex`, `sched_domains_mutex_lock/unlock()`.
  - Debug and validation: `sched_domain_debug_*()`, `topology_span_sane()`, `sched_debug_verbose`, `sched_verbose` early param.
  - Root-domain lifecycle: `init_defrootdomain()`, `alloc_rootdomain()`, `rq_attach_root()`, `sched_get_rd()`, `sched_put_rd()`.
  - Domain/group building: `sd_init()`, `build_sched_domain()`, `build_sched_groups()`, `build_overlap_sched_groups()`, `init_sched_groups_capacity()`, `cpu_attach_domain()`, `build_sched_domains()`.
  - Partition management: `sched_init_domains()`, `partition_sched_domains_locked()`, `partition_sched_domains()`, `detach_destroy_domains()`.
  - NUMA support: `sched_init_numa()`, `sched_reset_numa()`, `sched_update_numa()`, `sched_numa_find_closest()`, `sched_numa_find_nth_cpu()`, `sched_numa_hop_mask()`.
  - Asymmetry/EAS: `asym_cap_list`, `asym_cpu_capacity_scan()`, `build_perf_domains()`, `sched_energy_set()`.
- Dependencies:
  - Uses `sched.h`, cpumasks, RCU, hotplug state, energy model, cpufreq schedutil, housekeeping/isolation masks, NUMA node-distance data, and per-CPU storage.
- Integration role:
  - Supplies the domain tree consumed by load balancing and stats reporting.
  - Controls root-domain membership, overloaded masks, and optional energy-aware scheduling metadata.
  - Updates per-CPU cached topology pointers such as `sd_llc`, `sd_numa`, and `sd_asym_cpucapacity`.
- Risks:
  - Allocation and teardown are complex; there are many staged ownership transfers (`claim_allocations()`, RCU frees, refcounts on groups/sgc/root domains).
  - Overlapping NUMA domains require different group-building rules than regular exclusive topologies.
  - Topology correctness depends on architecture-provided masks and distances being sane and symmetric enough for scheduler assumptions.
  - Static keys for asym capacity, cluster support, and EAS must match rebuilt topology state.
- Study notes:
  - Read in this order: `sd_init()` -> `build_sched_domains()` -> `cpu_attach_domain()` -> partition/rebuild paths.
  - The comments on regular package topology and overlapping NUMA topology are essential; they explain why there are two separate group-construction algorithms.
  - `root_domain` attachment and perf-domain attachment are separate layers: balancing topology first, EAS metadata second.
