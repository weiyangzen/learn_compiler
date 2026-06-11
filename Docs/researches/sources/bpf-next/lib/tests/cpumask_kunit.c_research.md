# Research: sources/bpf-next/lib/tests/cpumask_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/cpumask_kunit.c`
- Purpose: KUnit coverage for cpumask query and iteration helpers.
- Important symbols/config: assertion macros compare iterator traversal counts to `cpumask_weight()` results. `test_cpumask_init()` seeds `mask_empty` and `mask_all`. Built-in dynamic masks are checked with `cpu_hotplug_disable()/enable()`.
- Dependencies: `<linux/cpu.h>`, `<linux/cpumask.h>`, KUnit, and runtime topology globals like `nr_cpu_ids`.
- Integration role: checks weight, first/last/next helpers, generic iterators, wrapped iterators, and built-in masks (`possible`, `online`, `present`).
- Risks: expectations are topology-dependent, so the suite assumes stable CPU-hotplug state while running; it verifies iterator cardinality, not ordering beyond what helper APIs imply.
- Study notes: the macros are the main value here; they encode how kernel developers expect `for_each_cpu*` iteration to relate to mask operations.
