# Research: sources/bpf-next/kernel/events/hw_breakpoint_test.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/events/hw_breakpoint_test.c`
Purpose: KUnit coverage for the slot-accounting logic in `hw_breakpoint.c`, especially CPU/task scoping transitions that are easy to regress.

Important symbols/configuration:
- `TEST_REQUIRES_BP_SLOTS()` skips cases when hardware exposes too few data breakpoint slots.
- `register_test_bp()` creates kernel perf counters with `HW_BREAKPOINT_RW`, address taken from `break_vars[idx]`.
- `fill_bp_slots()` and `fill_one_bp_slot()` build controlled occupancy scenarios.
- Test cases cover one CPU, many CPUs, one task/all CPUs, one task/one CPU, mixed scoping, two-task interactions, and transitions between all-CPU and single-CPU task breakpoints.

Dependencies/integration:
- Uses KUnit, perf breakpoint creation helpers, `hw_breakpoint_slots(TYPE_DATA)`, `hw_breakpoint_is_used()`, and `unregister_hw_breakpoint()`.
- Creates a dummy second task with `kthread_create()` to exercise per-task independence.

Risks:
- Tests assume the system is otherwise not using breakpoints; `test_init()` skips when `hw_breakpoint_is_used()` is already true.
- Many cases require at least two online CPUs and enough hardware slots, so coverage is environment-dependent.
- The global `test_bps[]` array and `__other_task` state make cleanup correctness important; `test_exit()` explicitly drains all registrations and validates no residual slot use.

Study notes:
- The most valuable cases are the “mixed” and transition tests, because they stress the global-vs-per-CPU histogram rebalancing paths in `toggle_bp_slot()`.
- `TEST_EXPECT_NOSPC()` makes the intended contract explicit: once accounted capacity is full, new registrations must fail with `-ENOSPC`, not a generic error.
