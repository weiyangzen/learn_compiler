# Research: sources/bcc/examples/usdt_sample/scripts/latency.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/scripts/latency.py`
Purpose: full event tracer for operation latency, emitting one perf event per request/response pair with IDs, input/output strings, timestamps, and computed duration. It is the richest user-visible USDT sample.

Important symbols/configuration: appended BPF defines `end_data_t` and `BPF_PERF_OUTPUT(operation_event)`; `trace_operation_end()` reads operation ID and output string from USDT args, joins with `start_hash`, computes `duration`, and submits the struct. Python mirrors the struct with `OperationEventData` and prints relative start time plus raw timestamps.

Dependencies/integration/risk/study notes: the event ABI depends on identical field order and sizes between C and `ctypes`. The main loop does not catch `KeyboardInterrupt`, so termination relies on the process being interrupted through `perf_buffer_poll()` behavior.
