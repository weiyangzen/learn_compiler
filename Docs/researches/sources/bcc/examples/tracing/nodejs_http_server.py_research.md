# Research: sources/bcc/examples/tracing/nodejs_http_server.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/nodejs_http_server.py`
Purpose: minimal Node.js USDT example tracing `http__server__request` and printing the request path from USDT arg 6. It demonstrates end-to-end `USDT(pid=...)`, `enable_probe(...)`, and `BPF(..., usdt_contexts=[u])`.

Important symbols/configuration: the eBPF program reads an address with `bpf_usdt_readarg(6, ...)`, copies a 128-byte user buffer with `bpf_probe_read_user`, then emits text via `bpf_trace_printk`. User space uses `trace_fields()` and `printb()` to consume the trace pipe.

Dependencies/integration/risk/study notes: tightly coupled to the probe ABI of the traced Node.js runtime; if arg ordering changes, output becomes wrong without verifier-visible failure. It uses `bpf_trace_printk`, so throughput and message size are limited, making this an example rather than a production transport.
