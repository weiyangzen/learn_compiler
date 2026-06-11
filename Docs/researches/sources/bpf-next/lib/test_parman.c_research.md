# Research: sources/bpf-next/lib/test_parman.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_parman.c`
Purpose: randomized self-test for `parman` using the list-sort algorithm (`PARMAN_ALGO_TYPE_LSORT`), verifying resize/move callbacks and array ordering invariants under repeated add/remove operations.

Important symbols/configuration: `TEST_PARMAN_*` constants size the random workload; `test_parman_resize()` and `test_parman_move()` are the host callbacks given to `parman_create()`; `test_parman_run()` randomly toggles item presence, while `test_parman_check_array()` validates ordering, index consistency, and resize-step slack rules.

Dependencies/integration: uses `linux/parman.h`, pseudo-random state, heap allocation, and module init/exit; only the lsort backend is exercised here.

Risks: randomized priorities are unique but non-deterministic apart from the fixed seed; correctness depends on mirror-maintaining `prio_array` exactly following `parman_item.index`. This test checks structural invariants, not performance.

Study notes: the key design is that `parman` drives external storage via resize/move callbacks, and the test validates that external mirror rather than inspecting `parman` internals directly.
