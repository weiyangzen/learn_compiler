# Research: sources/binutils-gdb/gdbserver/server.cc

Source group: `group-000410-d2d6f4351385`
Grouped report: `Docs/researches/groups/group-000410-d2d6f4351385_research.md`

## `sources/binutils-gdb/gdbserver/server.cc`
Purpose: main gdbserver control plane. It parses CLI options, creates/attaches inferiors, runs the event loop, negotiates RSP features, dispatches incoming packets, manages non-stop stop notifications, and coordinates target operations.

Important symbols/configuration:
- Global mode/state: `extended_protocol`, `non_stop`, `run_once`, `report_no_resumed`, `exit_requested`, `response_needed`, `server_waiting`.
- Connection-scoped protocol state: `g_client_state` via `get_client_state()`.
- Notification queue: `vstop_notif`, `notif_stop`, `queue_stop_reply`, `discard_queued_stop_replies`, `in_queued_stop_replies`.
- Packet dispatch: `process_serial_event` handles `q/Q/D/!/H/g/G/m/M/x/X/C/S/c/s/Z/z/k/T/R/v/?`.
- Extended packet handlers: `handle_query`, `handle_general_set`, `handle_v_requests`, `handle_qxfer`, `handle_status`, `handle_detach`, `handle_v_run`, `handle_v_attach`, `handle_v_kill`, `handle_v_cont`.
- qXfer object handlers: auxv, exec-file, features XML, libraries, svr4 libraries, osdata, siginfo, threads XML, traceframe-info, fdpic, btrace, btrace-conf.
- Feature negotiation: `qSupported` reply construction advertises capabilities based on target ops and `client_state`.
- CLI/runtime setup: `captured_main`, `main`, `gdbserver_usage`, `parse_debug_options`, `parse_debug_format_options`.

Dependencies:
- Uses nearly every subsystem shown: remote transport (`remote-utils`), target abstraction (`target.h`), target descriptions (`tdesc`), notifications, breakpoints, tracepoints, host I/O, XML builtins, job control, environment handling, event loop, selftests.
- Relies on many target callbacks (`supports_*`, `read_*`, `qxfer_*`, tracing, btrace, memory tagging, non-stop, monitor commands).

Integration role:
- Central orchestrator between GDB packets and target backend behavior.
- Maintains RSP semantics that are higher-level than raw transport: thread selection, resume semantics, detach/kill policy, qSupported negotiation, monitor command handling, memory-tagging protocol, branch-trace control, reconnection policy.

Risks:
- Very stateful: mixes process lifecycle, transport lifecycle, and per-connection negotiated capabilities.
- Packet handlers mutate global/current-thread state; non-stop vs all-stop paths diverge heavily.
- Several static caches (`handle_qxfer_threads`, `handle_qxfer_traceframe_info`, btrace caches) depend on offset-0 restart semantics.
- Error handling is split between empty replies, `E..` replies, thrown exceptions, and forced exit paths.
- `process_serial_event` is large and protocol-sensitive; adding new packets risks unintended interactions with `response_needed`, `new_packet_len`, or selected-thread invariants.

Study notes:
- Start with `captured_main` for lifecycle, then `process_serial_event`, then `handle_query`/`handle_general_set`/`handle_v_requests`.
- The selftests embedded here document intended memory-tagging parsing/reply formats and a register-cache edge case.
