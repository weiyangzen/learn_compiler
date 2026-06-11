# Research: sources/bpf-next/tools/perf/builtin-probe.c

Source group: `group-004442-d89392ff9761`
Grouped report: `Docs/researches/groups/group-004442-d89392ff9761_research.md`

## `sources/bpf-next/tools/perf/builtin-probe.c`
- Purpose: implements `perf probe` for adding, deleting, listing, and introspecting kprobes/uprobes from probe definitions, line specs, and function/variable queries.
- Important symbols:
  - Global `params` struct holds command mode, target path/module, filter, namespace info, parsed events, and line range.
  - `parse_probe_event()` and `parse_probe_event_argv()` convert CLI input into `struct perf_probe_event`.
  - `opt_set_target()` / `set_target()` select uprobe or module targets; `opt_set_target_ns()` captures namespace context.
  - `perf_add_probe_events()` converts, applies, and prints resulting trace events.
  - `perf_del_probe_events()` and `del_perf_probe_caches()` remove probe definitions or cached entries.
- Configuration:
  - Many features depend on `HAVE_LIBDW_SUPPORT`; without it, line/vars/source-oriented options are disabled.
  - Filters are accumulated with `params_add_filter()` using `strfilter`.
  - `probe_conf` flags drive behavior such as `force_add`, `show_ext_vars`, `no_inlines`, `cache`, `bootconfig`, and `max_probes`.
- Dependencies:
  - Uses probe-specific subsystems: probe finder, probe event conversion/application, probe files, probe cache, symbol configuration, build-id cache, and namespace helpers.
  - Target resolution can use `nsinfo__realpath()` and namespace switching context.
- Integration role:
  - This file is the CLI/control plane over deeper probe parsing and tracefs/cache manipulation layers.
  - `cmd_probe()` just wraps lifecycle; `__cmd_probe()` performs the actual command selection and execution.
- Risks:
  - Target binding is order-sensitive: `-x/-m` must follow probe definitions, enforced late.
  - The code carefully avoids double cleanup after failed `perf_add_probe_events()` by zeroing `params->nevents`; this is a fragile ownership edge.
  - Behavior differs substantially between cache mode, online kernel probe files, and offline target parsing.
- Study notes:
  - Read command dispatch in `__cmd_probe()` first, then the add/delete helpers.
  - The visible code mainly validates inputs and orchestrates helper libraries; most semantic heavy lifting is delegated to probe utility layers.
