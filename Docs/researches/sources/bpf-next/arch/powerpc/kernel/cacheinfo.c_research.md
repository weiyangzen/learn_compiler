# Research: sources/bpf-next/arch/powerpc/kernel/cacheinfo.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cacheinfo.c`
- Purpose: builds per-CPU cache topology/sysfs exposure from device tree, matching Linux cacheinfo conventions.
- Important symbols: `struct cache`, `struct cache_dir`, `struct cache_index_dir`, `cache_type_info[]`, lifecycle paths `cache_chain_instantiate()`, `cacheinfo_cpu_online()`, `cacheinfo_cpu_offline()`, and sysfs attribute creators.
- Dependencies: OF cache nodes/properties, CPU hotplug serialization, per-CPU storage, cpumasks, kobjects/sysfs, and thread-group sharing metadata from `asm/cputhreads.h`.
- Integration role: maintains a shared cache-object graph plus per-CPU `/sys/devices/system/cpu/cpuX/cache/indexY` directories, including `type`, `level`, `shared_cpu_{map,list}`, and optional size/line/set/associativity files.
- Risks/study notes: topology reuse depends on `(device_node, group_id)` identity; split I/D caches are represented as sibling `struct cache` objects sharing the same OF node; most invariants are only checked with `WARN_ONCE`, so malformed DT/cache chains degrade late.
