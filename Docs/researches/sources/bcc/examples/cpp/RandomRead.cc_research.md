# Research: sources/bcc/examples/cpp/RandomRead.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/RandomRead.cc`
- Purpose: raw-tracepoint example monitoring `urandom_read`, optionally filtered by cgroup and with configurable memlock handling.
- Important symbols/deps: BPF raw tracepoint handler reads `got_bits` from `ctx->args[0]`, emits perf events, and optionally checks `BPF_CGROUP_ARRAY`; userspace toggles `allow_rlimit`, optionally sets a strict `RLIMIT_MEMLOCK`, attaches `urandom_read`, opens a perf buffer, and calls `free_bcc_memory()`.
- Integration/risk/study: shows several BCC runtime knobs at once; the cgroup filter is compile-flag driven (`-DCGROUP_FILTER=1`), and freeing BCC memory after setup is a notable long-running-tool pattern.
