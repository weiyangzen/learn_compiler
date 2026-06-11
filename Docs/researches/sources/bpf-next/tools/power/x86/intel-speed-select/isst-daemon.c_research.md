# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst-daemon.c

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst-daemon.c`
- Purpose: OOB/polling daemon support for reacting to config-level changes and reapplying CPU isolation policy automatically.
- Important symbols/config: `per_package_levels_info` / `per_package_levels_tm` cache last observed level and debounce timestamps; `process_level_change()` performs the actual reconciliation; `isst_daemon()` chooses daemonized vs foreground operation.
- Dependencies: relies on the shared topology/feature helpers from the CLI core (`isst_get_ctdp_levels`, `isst_get_coremask_info`, `set_cpu_online_offline`, `isolate_cpus`, `enable_cpuset_controller`) and HFI hooks `hfi_main()` / `hfi_exit()`.
- Integration role: entered from `isst-config.c` when `--oob` is used. It is not a generic daemon framework; it specifically watches for cTDP level transitions and mirrors them into online/offline or cgroup-v2 isolation state.
- Risks: signal handler calls non-async-signal-safe code (`hfi_exit()`, `exit()`), pidfile cleanup is minimal, and daemonization closes all FDs aggressively. The `poll_interval < 0` path calls `hfi_main()` and then immediately prints “Must specify poll-interval”, which looks inconsistent or unfinished. State is keyed by fixed max package/die/punit constants.
- Study notes: start with `process_level_change()`. It is the behavioral core and reuses the same isolation logic as `set_tdp_level_for_cpu()` in the CLI.
