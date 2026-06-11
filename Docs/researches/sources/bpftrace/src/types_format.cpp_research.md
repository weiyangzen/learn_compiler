# Research: sources/bpftrace/src/types_format.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/types_format.cpp`
Formats runtime `OpaqueValue` blobs into printable/output-plugin values based on `SizedType`, and formats whole BPF maps including histograms, linear histograms, time series, per-CPU reductions, records, tuples, strings, stacks, symbols, timestamps, and aggregate map values. It depends heavily on `BPFtrace` runtime helpers (`resolve_*`, `get_stack`, config), `ast::CDefinitions`/BTF enum definitions, `RequiredResources` map metadata, and utility reducers in `util/stats.h`. Integration role: this is the bridge from raw kernel/user memory layouts into frontend-visible output objects. Risks: formatting assumes precise ABI layouts for stack/build-id/buffer/timestamp/cgroup event payloads; string truncation uses a heuristic that may append the truncation trailer for exact-fit strings; sorting is only implemented for integer/string keys; record bitfield extraction only supports 8/16/32/64-bit integer bitfields.
