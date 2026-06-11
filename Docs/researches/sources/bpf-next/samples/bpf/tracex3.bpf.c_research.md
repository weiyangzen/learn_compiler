# Research: sources/bpf-next/samples/bpf/tracex3.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex3.bpf.c`
- Purpose: block I/O latency heatmap sample using tracepoints for request start and completion.
- Key pieces: `bpf_prog1()` on `tracepoint/block/block_io_start` stores start time in `my_map`; `bpf_prog2()` on `block_io_done` computes latency, converts it to a log-scaled bucket index with `log2l()`, and increments the corresponding slot in per-CPU array `lat_map`.
- Integration/risk/study notes: paired with `tracex3_user.c`; the declared map key type for `my_map` is `long` but the code uses `struct start_key`, which is a notable mismatch and worth verifying against actual generated BTF/map metadata expectations; histogram bucketing is approximate by design.
