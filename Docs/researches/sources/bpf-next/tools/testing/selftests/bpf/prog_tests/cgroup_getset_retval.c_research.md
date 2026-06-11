# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_getset_retval.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_getset_retval.c`
Purpose: extensive coverage for errno/retval propagation APIs across cgroup `setsockopt` and `getsockopt` hooks, including defaulting, override precedence, legacy reject compatibility, ctx/helper synchronization, and hook exposure constraints.

Important symbols/configuration: many focused helpers (`test_setsockopt_set`, `test_setsockopt_override`, `test_getsockopt_retval_sync`, etc.) each attach one or more programs from dedicated skeletons, invoke socket ops, and inspect `invocations`, `retval_value`, `ctx_retval_value`, and `assertion_error`. `exposed_hooks[]` is generated from `cgroup_getset_retval_hooks.h` to assert load-time accept/reject behavior per hook.

Dependencies/integration: depends on three skeletons plus a live UDP socket in a joined cgroup.

Risks: semantics are subtle and order-dependent; these tests codify a specific contract for how helper-visible retval and syscall errno interact across multiple attached programs. Any kernel contract shift will fail exact assertions.

Study notes: this file is effectively the executable spec for the newer get/set-retval hook semantics.
