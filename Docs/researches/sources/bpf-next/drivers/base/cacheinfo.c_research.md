# Research: sources/bpf-next/drivers/base/cacheinfo.c

Source group: `group-001053-fa998e4598dd`
Grouped report: `Docs/researches/groups/group-001053-fa998e4598dd_research.md`

## `sources/bpf-next/drivers/base/cacheinfo.c`

- Purpose: generic cache-topology discovery and sysfs export for CPUs. It tracks per-CPU cache leaves, populates sharing relationships, exposes `/sys/devices/system/cpu/cpuX/cache/indexY/*`, and updates cache-derived per-CPU slice sizing as CPUs hotplug.
- Important symbols:
  - Per-CPU state: `ci_cpu_cacheinfo`, `ci_cache_dev`, `ci_index_dev`; helpers like `cache_leaves(cpu)` and `per_cpu_cacheinfo_idx(cpu, idx)`.
  - Validity/sharing tests: `last_level_cache_is_valid()`, `last_level_cache_is_shared()`, `cache_leaves_are_shared()`.
  - Discovery pipeline: `fetch_cache_info()` allocates based on early topology count, `detect_cache_attributes()` finalizes levels/leaves and shared maps.
  - Arch/firmware hooks are weak: `cache_setup_acpi()`, `early_cache_level()`, `init_cache_level()`, `populate_cache_leaves()`, `cache_get_priv_group()`.
  - Device-tree-specific parsing under `CONFIG_OF`: `init_of_cache_level()`, `cache_setup_of_node()`, property readers for size/line size/sets/associativity, and cache ID derivation via `cache_of_set_id()`.
  - Hotplug/sysfs lifecycle: `cacheinfo_cpu_online()`, `cacheinfo_cpu_pre_down()`, `cache_add_dev()`, `cpu_cache_sysfs_init/exit()`, registered by `cpuhp_setup_state()` in `cacheinfo_sysfs_init()`.
- Dependencies/configuration:
  - DT support is gated by `CONFIG_OF`; ACPI is used when DT is absent and `acpi_disabled` is false.
  - Many behaviors are delegated to arch code via weak functions and `use_arch_cache_info()`.
  - Uses CPU hotplug, cpumasks, per-CPU storage, and generic device/sysfs helpers from driver core.
- Integration role: sits between firmware/arch cache description and userspace-visible topology. It also feeds kernel-internal sizing through `per_cpu_data_slice_size` and `setup_pcp_cacheinfo()`.
- Risks:
  - Shared state inference falls back to heuristics when DT/ACPI data is missing (`use_arch_info` path assumes L1 private, higher levels shared), so correctness depends on architecture callbacks in weak hook users.
  - `cache_private_groups` is a static mutable array reused across calls; it assumes a single private group shape is acceptable for all leaves once set.
  - Cache info memory is intentionally “never freed” across hotplug in some paths; lifecycle is optimized for reuse, so changes must preserve those assumptions.
  - Shared-map setup/removal depends on matching level and type before comparing IDs/tokens; partial population can leave sysfs less informative if arch hooks do not fully initialize leaves.
- Study notes: the critical split is “count/allocate first, populate later.” Follow `fetch_cache_info()` and `detect_cache_attributes()` separately. For DT systems, note that `fw_token` often carries node identity when `CACHE_ID` is unavailable.
