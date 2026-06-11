# Research: sources/bpf-next/kernel/trace/fprobe.c

Source group: `group-003942-4dd85384ef03`
Grouped report: `Docs/researches/groups/group-003942-4dd85384ef03_research.md`

## `sources/bpf-next/kernel/trace/fprobe.c`
Purpose: implements `fprobe`, a lightweight ftrace-based probe facility for function entry and optional return, with support for address/symbol/filter registration and module-safe teardown.

Important symbols/configuration:
- Global registries:
  - `fprobe_table` tracks probe instances by `struct fprobe *`.
  - `fprobe_ip_table` (`rhltable`) maps ftrace IPs to one or more `fprobe_hlist_node`s.
  - `fprobe_mutex` serializes registration/unregistration and table mutation.
- Two execution modes:
  - Pure entry probes use `fprobe_ftrace_ops` and `fprobe_ftrace_entry()` when `CONFIG_DYNAMIC_FTRACE_WITH_ARGS` or `_WITH_REGS` is available.
  - Entry+exit probes use shared `fprobe_graph_ops` with `fprobe_fgraph_entry()` and `fprobe_return()`, piggybacking on function graph tracing.
- Shadow-stack payload format for exit probes:
  - `write_fprobe_header()` / `read_fprobe_header()` store `struct fprobe *` plus entry-data size on the fgraph reserved-data area.
  - Archs may override the header encoding via `ARCH_DEFINE_ENCODE_FPROBE_HEADER`.
- Registration APIs:
  - `register_fprobe()`, `register_fprobe_ips()`, `register_fprobe_syms()`, `unregister_fprobe()`.
  - `fprobe_count_ips_from_filter()` counts symbol matches without registering.
  - Address discovery uses `get_ips_from_filter()` and `get_ftrace_locations()`.

Dependencies and integration role:
- Built on ftrace, function graph tracing, kallsyms/module kallsyms, `rhltable`, RCU, and optional kprobe-sharing semantics (`fprobe_shared_with_kprobes()` path).
- `fprobe_fgraph_entry()` uses `fgraph_reserve_data()` from `fgraph.c` to preserve per-probe entry data until function return.
- Module notifier cleanup removes probes whose target text is unloading and updates ftrace filter sets accordingly.

Risks:
- Registration/removal must keep three things in sync: hash tables, ftrace/fgraph filter IPs, and RCU-visible node lifetime. Failure paths call `synchronize_rcu()` or use `kfree_rcu()` for safety.
- Entry-only vs exit-enabled probes are tracked separately (`nr_ftrace_fprobes`, `nr_fgraph_fprobes`); wrong accounting would leak registrations or remove shared hooks too early.
- Exit probe dispatch depends on shadow-stack header decoding; size mismatches or stale `struct fprobe *` references are guarded but still high impact.
- Pattern-based registration increments module refs per matched symbol; callers rely on cleanup to avoid dangling module text targets.

Study notes:
- The main design split is “ftrace fast path for entry-only” versus “fgraph path when returns are needed.”
- `fprobe_init()` normalizes `entry_data_size` to `sizeof(long)` alignment and resolves each requested address through `ftrace_location()`, which is the actual patchable probe point.
- Module unload handling is not optional here; read `fprobe_module_callback()` to understand how probe nodes are detached before code disappears.
