# Research: sources/bpf-next/tools/perf/util/thread-stack.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/thread-stack.c`
Implements synthetic thread call stack reconstruction from branch/call/return samples, plus optional branch ring-buffer capture and call/return export via `call_return_processor`. Important symbols are `struct thread_stack`, `struct thread_stack_entry`, `thread_stack__event()`, `thread_stack__process()`, sampling helpers, late-sample trimming, retpoline handling, and per-CPU idle-thread special-casing. Dependencies are broad: `thread`, `machine`, `symbol`, `call-path`, perf sample flags, and branch stack ABI types; this file sits in the middle of perf’s callchain reconstruction pipeline. Main risks are heuristic mismatch recovery (`no_call`, `no_return`, `non_call`, trace discontinuities, kernel/user transitions, x86 retpoline detection), so study it as state-machine code with many edge-case recovery paths rather than a simple stack implementation.
