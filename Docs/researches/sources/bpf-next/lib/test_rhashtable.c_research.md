# Research: sources/bpf-next/lib/test_rhashtable.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_rhashtable.c`
Purpose: broad self-test and benchmark for `rhashtable` and `rhltable`, covering insertion/removal, max-size enforcement, duplicate-key rhlist behavior, traversal under resize, and concurrent multi-threaded access.

Important symbols/configuration: module params (`parm_entries`, `runs`, `max_size`, `shrinking`, `size`, `tcount`, `enomem_retry`) shape workload; `insert_retry()` normalizes `-EBUSY`/optional `-ENOMEM` retry behavior; `test_rhashtable()`, `test_rhltable()`, `test_insert_duplicates_run()`, and `threadfunc()` are the main suites. `test_rht_params` and `test_rht_params_dup` define normal vs duplicate-list table behavior.

Dependencies/integration: depends on rhashtable/rhltable core, RCU, kthreads, vmalloc, waitqueues, and random helpers; `test_rht_init()` runs both single-thread and optional multi-thread modes.

Risks: this mixes benchmarking with validation, so timings and occasional resize-related traversal events (`-EAGAIN`) are expected. Multi-thread tests rely on coordinated startup via `startup_count`; failures may expose concurrency bugs or resource exhaustion. Some workloads can be expensive (`rhltable_remove` comment notes long runtimes).

Study notes: use this file to understand API surfaces: `rhashtable_insert_fast/remove_fast/lookup_fast`, walker API, `rhltable_insert/remove/lookup`, and how duplicate entries are represented through `rhlist_head`.
