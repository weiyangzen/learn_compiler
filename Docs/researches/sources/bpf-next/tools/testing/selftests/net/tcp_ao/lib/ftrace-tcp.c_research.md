# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/ftrace-tcp.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/ftrace-tcp.c`
- Purpose: TCP-specific tracepoint expectation/matching layer built on the generic ftrace facility.
- Important symbols/config: `trace_event_names[]` maps `enum trace_events` to kernel event names; `expected_trace_point` stores required and optional match fields; `exp_tps` is the mutable expected-event registry guarded by `exp_tps_mutex`.
- Core implementation: parses saved trace lines into `trace_point` structs, matches them against expected events in `lookup_expected_event()`, and reports unmatched expectations or unexpected preserved lines in `print_match_stats()` / `check_free_events()`.
- Dependencies/integration: plugs into generic tracer creation via `create_ftracer()` and `setup_trace_event()` from `ftrace.c`; uses namespace cookies `ns_cookie1/ns_cookie2` for trace filters.
- Risks/study notes: parsing is string-format fragile and tied to exact tracepoint output layout; matching is linear over expectations, which is acceptable for selftests but not scalable. Good file to study for how AO tests assert kernel-internal events without BPF/perf tooling.
