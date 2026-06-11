# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_flush_test.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_flush_test.c`
Purpose: post-test safety check that all GTs go idle and no GT is wedged.

Important symbols/configuration: `igt_flush_test()` scans all GTs, notes max engine preempt timeout, waits up to `2x` that timeout for idle, wedges GT on timeout, and reports callsite via `__builtin_return_address(0)`.

Dependencies/integration: used broadly in live teardown paths and explicit post-test checks.

Risks: timeout heuristic is empirical; a failure here usually means prior test leaked GPU work or deadlocked submission.

Study notes: this is the standard “system still healthy?” gate for live tests.
