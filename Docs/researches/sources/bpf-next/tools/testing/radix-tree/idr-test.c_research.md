# Research: sources/bpf-next/tools/testing/radix-tree/idr-test.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/radix-tree/idr-test.c`
- Purpose: extensive userspace correctness, stress, and concurrency tests for IDR/IDA APIs, including embedded inclusion of kernel `test_ida.c`.
- Important symbols: many focused tests (`idr_alloc_test`, `idr_null_test`, `idr_u32_test`, `idr_find_test`, `ida_check_nomem`, `ida_thread_tests`, etc.), callbacks like `item_idr_free()`, and local `main()` fallback.
- Dependencies: IDR/IDA kernel APIs, `test.h`, pthreads/RCU helpers, and direct include of `../../../lib/test_ida.c` with module macros neutralized.
- Integration role: validates IDR/IDA semantics in a userspace harness, including edge IDs, NULL payloads, cyclic allocation, ENOMEM paths, and multithreaded races.
- Risks: intentionally stressful concurrent tests run for wall-clock time and may be nondeterministic if the harness has latent race bugs; includes kernel source directly, so interface drift matters.
- Study notes: `idr_find_test_1()` and thread-based IDA tests are the best places to study RCU-safety expectations under concurrent mutation.
