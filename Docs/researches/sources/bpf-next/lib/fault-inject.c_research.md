# Research: sources/bpf-next/lib/fault-inject.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/fault-inject.c`
- Purpose: generic fault-injection engine used by multiple failure simulators.
- Important symbols/config: `setup_fault_attr()` parses `interval,probability,space,times`; `should_fail_ex()` applies `fail_nth`, task filter, stacktrace filter, space/interval/probability gates; debugfs helpers create live tuning files; configfs support mirrors the same fields through generated attributes.
- Dependencies/integration: depends on per-CPU PRNG state, atomic counters, optional `CONFIG_FAULT_INJECTION_STACKTRACE_FILTER`, optional debugfs/configfs, and `current->fail_nth` / `task->make_it_fail`.
- Risks/study notes: randomness is intentionally non-cryptographic, `attr->count` is plain mutable state so interval accounting is approximate under concurrency, and live debug/config files can mutate failure policy while code is running.
