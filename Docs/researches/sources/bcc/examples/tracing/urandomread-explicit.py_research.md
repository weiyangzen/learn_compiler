# Research: sources/bcc/examples/tracing/urandomread-explicit.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/urandomread-explicit.py`
Purpose: older tracepoint example that manually defines the tracepoint argument struct and attaches with `attach_tracepoint()`. It prints `got_bits` from `random:urandom_read`.

Important symbols/configuration: `struct urandom_read_args` mirrors the tracepoint format file, and `printarg()` emits `args->got_bits` through `bpf_trace_printk`. User space reads with `trace_fields()` and prints a standard header.

Dependencies/integration/risk/study notes: compared with `urandomread.py`, this version makes the ABI dependency explicit and more brittle. It is useful for studying raw tracepoint argument layout when `TRACEPOINT_PROBE` macros are not used.
