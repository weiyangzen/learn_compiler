# Research: sources/bcc/examples/tracing/stack_buildid_example.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/stack_buildid_example.py`
Purpose: sample perf-event profiler that records user stacks with build-ID-backed stack traces and prints resolved symbols after a short capture window. It showcases `BPF_STACK_TRACE_BUILDID` instead of plain address stacks.

Important symbols/configuration: `counts` hashes `(pid, user_stack_id, comm)` to sample counts; `stack_traces.get_stackid(&ctx->regs, BPF_F_USER_STACK)` captures user stacks on `PerfSWConfig.CPU_CLOCK`. `Get_libc_path()` and `b.add_module(...)` seed the symbol cache for offline resolution.

Dependencies/integration/risk/study notes: requires kernel support for build-ID stack traces and assumes relevant DSOs/binaries are manually added with `add_module()`, otherwise symbolization is partial. It samples only `cpu=0`, so results are not system-wide and skew toward whatever runs there.
