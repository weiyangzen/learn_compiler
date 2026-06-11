# Research: sources/bpftrace/src/bpftrace.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/bpftrace.cpp`
- Purpose: main runtime orchestration for a `BPFtrace` session. It filters probes, loads bytecode, prepares unwind/BTF/output state, attaches probes in deterministic order, runs begin/test/bench/end probes, polls ring/perf buffers, prints maps, and handles finalization.
- Important symbols/configuration: global debug/quiet/verbose/dry-run flags; `log_probe_attach_failure()`, `set_rlimit_nofile()`, `attach_reverse()`; `PerfEventContext` plus `event_printer()` dispatching `async_action::AsyncHandlers`; `run()` as the central execution path; `poll_output()` for ringbuf/perf-buffer drain logic; `get_buffer_pages()` deriving buffer sizing from `config_->perf_rb_pages` or available memory.
- Dependencies/integration: heavily tied to `BpfBytecode`, `AttachedProbe`, `BTF`, `BPFfeature`, `Config`, `output::*`, async actions, libbpf/bcc APIs, child/process monitors, DWARF unwind loaders, and symbol resolvers. It is the glue between AST-derived probe resources and the live kernel/user-space tracing session.
- Risks: many runtime branches depend on kernel/libbpf behavior; attach failure policy is config-driven; test/benchmark execution uses `bpf_prog_test_run_opts` with kernel-version quirks; output polling stops on signals/child death/finalize and can silently skip remaining events if state flips; symbol/path helpers read `/proc`, `/etc/passwd`, `/proc/kallsyms`; regex probe filters disable autoload on filtered programs.
- Study notes: attachment ordering matters because kernel probe firing order is inconsistent; iter probes are exclusive and handled via `bpf_iter_create`; DWARF unwind data must currently be parsed before program load because maps are resized up front; event loss is tracked both incrementally and at shutdown.
