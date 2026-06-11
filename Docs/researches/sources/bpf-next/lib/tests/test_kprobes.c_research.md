# Research: sources/bpf-next/lib/tests/test_kprobes.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/test_kprobes.c`
Purpose: sanity tests for `kprobe`, `kprobes`, `kretprobe`, recursion/missed counts, and stacktrace correctness through kretprobe trampolines. It covers both single and batched registration APIs.

Important symbols/config: `kp`, `kp2`, `kp_missed`, `rp`, `rp2`, and optionally `rp3/rp4` under `CONFIG_ARCH_CORRECT_STACKTRACE_ON_KRETPROBE`. `kprobes_test_init()` wires function pointers to noinline targets and seeds randomized input.

Dependencies/integration: built on kprobes/kretprobes, stacktrace helpers, random input, and KUnit. The stacktrace cases also depend on whether the test is built as a module and whether the arch promises correct unwinding through kretprobe trampolines.

Risks/study notes: runtime behavior is highly arch/config sensitive; recursion accounting (`nmissed == 2`) is a subtle contract being asserted. The commented-out assertion in `test_stacktrace_on_nested_kretprobe()` suggests historical fragility or nonuniform behavior.
