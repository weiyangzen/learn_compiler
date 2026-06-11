# Research: sources/bpf-next/include/linux/sched/topology.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/topology.h`
Purpose: scheduler topology and scheduling-domain construction API. It generates `SD_*` enums from `sd_flags.h`, defines `sched_domain` / topology-level structures, and exposes topology queries and rebuild hooks.
Key symbols: `sched_domain`, `sched_domain_shared`, `sched_domain_topology_level`, `sched_domain_span()`, `partition_sched_domains()`, `alloc/free_sched_domains()`, topology mask callbacks, `rebuild_sched_domains_energy()`, and arch capacity/pressure hooks.
Integration / risks / study notes: `sched_domain_span()` deliberately avoids C flexible-array syntax due to initialization hazards; that comment is important for any layout-sensitive work. This header sits at the center of SMP load balancing, capacity asymmetry, cache sharing, and energy-aware scheduling topology setup.
