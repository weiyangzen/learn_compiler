# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst-config.c

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst-config.c`
- Purpose: main `intel-speed-select` CLI. It detects CPU/platform type, builds CPU/package/die/punit topology, parses global and per-feature commands, and dispatches to platform-agnostic ISST helpers for perf-profile, base-freq, turbo-freq, core-power, turbo-mode, and OOB daemon mode.
- Important symbols/config: `version_str`, `supported_api_ver`, global CLI state (`tdp_level`, `fact_bucket`, `fact_trl`, `current_clos`, `auto_mode`, `cgroupv2`, `read_only`), topology caches (`cpu_map`, `present_cpumask`, `target_cpumask`), and command tables `isst_cmds` / `clx_n_cmds`. `create_cpu_map()` is the core discovery path; `process_command()` is the command router.
- Dependencies: hard-wired to `/dev/isst_interface`, sysfs CPU topology/cpufreq/cgroup files, `/proc/cpuinfo`, and the abstraction/display layers in `isst-core.c` and `isst-display.c`. API version selects mailbox vs TPMI backend indirectly through `isst_fill_platform_info()`.
- Integration role: owns platform detection (`is_clx_n_platform`, `is_spr_platform`, `is_emr_platform`, `is_icx_platform`), privilege gating, target CPU selection, and the fallback behavior for CLX-N systems where hardware control is limited and sysfs-derived approximations are used.
- Risks: extensive mutable global state makes flows order-dependent; many helpers call `exit()` directly, so this is not reusable as a library. Topology cache file `/var/run/isst_cpu_topology.dat` can go stale. CPU online/offline and cgroup isolation paths are invasive and rely on kernel/sysfs layout. Several `struct option` entries declare `required_argument` for flags that are handled like no-argument switches (`online`, `cgroupv2`, `cpu0-workaround`), which is easy to misread and may be brittle. CPU lists are not deduplicated.
- Study notes: trace execution from `cmdline()` -> `isst_fill_platform_info()` -> `create_cpu_map()` -> `process_command()`. For feature behavior, the most useful callback entry points are `set_tdp_level_for_cpu()`, `set_pbf_for_cpu()`, `set_fact_for_cpu()`, and the CLOS helpers.
