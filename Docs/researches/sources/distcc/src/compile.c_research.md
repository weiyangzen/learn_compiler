# Research: sources/distcc/src/compile.c

## Purpose
`compile.c` is the core client-side orchestration engine. It decides whether to build locally or remotely, manages host selection and retry behavior, coordinates preprocessing versus pump/include-server workflows, handles dependency side files, and performs discrepancy tracking when remote and local results differ.

## Important APIs/Data Structures
- `dcc_build_somewhere_timed(...)`: public timed wrapper around the main scheduling routine.
- Internal `dcc_build_somewhere(...)`: central state machine for local/remote compilation.
- `dcc_fresh_dependency_exists(...)`: inspects a `.d` file to detect dependencies modified during the build.
- `dcc_discrepancy_filename(...)`, `dcc_read_number_discrepancies(...)`, and `dcc_note_discrepancy(...)`: manage the pump discrepancy counter file.
- Cross-toolchain helpers: `dcc_rewrite_generic_compiler`, `dcc_add_clang_target`, `dcc_gcc_rewrite_fqn`.
- Local-fallback helpers: `bad_host(...)`, `dcc_compile_local(...)`, and `dcc_please_send_email_after_investigation(...)`.
- Global `dcc_scan_includes`: toggles include-scanning-only mode.

## Control Flow
The main routine expands `-Wp` options, derives the discrepancy file, scans and normalizes compiler args, optionally rewrites generic compiler names, and then enters a host-pick loop. If a remote host is selected, it may lock local CPU slots for preprocessing, adjust pump mode based on environment or prior discrepancies, talk to the include server or run local cpp, prepare server-side argv, and call `dcc_compile_remote()`. On remote transport failure it can dislike the host and retry another one; on remote compiler failure it usually retries locally to distinguish user source errors from distribution bugs. Local fallback acquires the appropriate local slot, runs the compiler, and may increment discrepancy counters or trigger email logging if local and remote outcomes differ.

## Dependencies
This file ties together most of the client subsystem: host scheduling, locks, preprocessing, include-server interfaces, backoff, bulk transfer, dependency-file helpers, email logging, cross-toolchain path rewriting, and state/timing utilities.

## Integration Points
`distcc.c` invokes `dcc_build_somewhere_timed()` as the client's main workhorse. Pump mode integrates with `pump.in`, include-server environment variables, `clirpc.c` multi-file transfer, `dotd.c`, and `emaillog.c`. Host backoff and host-list selection connect to scheduler and lock subsystems outside this subset.

## Risks
This is a high-complexity coordinator with multiple intertwined states: local versus remote, client-side versus server-side cpp, retry loops, and lock ownership. Comments already note awkwardness from storing cpp policy on `struct dcc_hostdef`. There are several intentionally conservative fallbacks that can mask root causes by collapsing into local compilation. Pump discrepancy detection depends on synchronized conventions with `pump.in` and on filesystem timestamps being meaningful.

## Test/Build Signals
Critical signals include successful remote compile, retry-on-remote-error behavior, clean fallback when hosts fail or unsupported directives appear, proper pump include scanning, dependency freshness suppression of discrepancy emails, and correct demotion from pump mode after repeated discrepancies. Timing logs from `dcc_build_somewhere_timed()` and warning logs around fallbacks are useful runtime indicators.
