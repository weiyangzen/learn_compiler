# Research: sources/bpf-next/lib/tests/test_fprobe.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/test_fprobe.c`
Purpose: sanity tests for `fprobe` entry/exit instrumentation, symbol-pattern registration, per-probe private data, skip behavior, and multiple probes on one target. The target functions are indirect/noinline to keep them probeable.

Important symbols/config: `fp_entry_handler`, `fp_exit_handler`, `register_fprobe()`, `register_fprobe_syms()`, `entry_data_size`, and `nmissed`. `get_ftrace_location()` resolves the actual ftrace site via `kallsyms_lookup_size_offset()` and `ftrace_location_range()`.

Dependencies/integration: tied to ftrace/fprobe internals and KUnit. `fprobe_test_init()` seeds random input and captures target instruction pointers used by the handlers for correctness checks.

Risks/study notes: heavily execution-environment-dependent; preemption state and ftrace availability matter. `entry_return_value` demonstrates that nonzero entry return suppresses exit handling, which is a key semantic to remember.
