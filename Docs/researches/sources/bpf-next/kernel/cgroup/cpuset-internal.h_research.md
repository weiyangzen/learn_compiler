# Research: sources/bpf-next/kernel/cgroup/cpuset-internal.h

Source group: `group-003908-b9be8b431a12`
Grouped report: `Docs/researches/groups/group-003908-b9be8b431a12_research.md`

## `sources/bpf-next/kernel/cgroup/cpuset-internal.h`
- Purpose: internal cpuset definitions shared by cpuset implementation files, covering state layout, legacy/v2 mask semantics, helper predicates, traversal macros, and v1 extension hooks.
- Important symbols: `struct cpuset` embeds `struct cgroup_subsys_state` and stores configured/effective CPU and memory masks, exclusive CPU state, partition metadata (`partition_root_state`, `remote_partition`, `prs_err`), attach tracking, deadline accounting, and v1-only `fmeter`, `relax_domain_level`, `uf_node`.
- Configuration details: comments explicitly distinguish default hierarchy behavior from legacy hierarchy behavior for `cpus_allowed`, `mems_allowed`, `effective_*`, and `exclusive_cpus`; `CONFIG_CPUSETS_V1` controls availability of legacy files/helpers and extra fields.
- Dependencies/integration: depends on generic cgroup APIs (`task_css`, `cgroup_is_populated`, css iteration), CPU/memory mask types, scheduler isolation/housekeeping, union-find, and cpuset locking assertions.
- Integration role: serves as the ABI between generic cgroup core and cpuset code by standardizing cpuset state access (`css_cs()`, `task_cs()`, `parent_cs()`), online/populated checks, and descendant iteration macros used under RCU.
- Risks: semantic overload in `struct cpuset` is high, especially around configured vs effective vs exclusive CPU masks and partition-root state; helpers assume correct lock/RCU context; v1-only fields remain compiled into the type under config, so readers need to separate legacy behavior from v2 behavior carefully.
- Study notes: start from the large struct comments, then map each field to the helper families below it; the v1 function declarations at the end show which behavior is split out to `cpuset-v1.c`.
