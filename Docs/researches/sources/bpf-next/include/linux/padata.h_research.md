# Research: sources/bpf-next/include/linux/padata.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/padata.h`
- Parallel-data processing API for ordered parallelism and multithreaded chunking.
- Important symbols/config: job structs (`padata_priv`, `padata_mt_job`), internal scheduling structs (`padata_list`, `padata_serial_queue`, `parallel_data`, `padata_shell`, `padata_instance`), and APIs like `padata_alloc()`, `padata_do_parallel()`, `padata_do_serial()`, `padata_do_multithreaded()`, and `padata_set_cpumask()`. Real support needs `CONFIG_PADATA`.
- Dependencies/integration: combines per-CPU lists, workqueues, kobjects, RCU-swappable control structures, and CPU masks to provide ordered completion after parallel execution.
- Risks/study notes: ordering is sequence-number based, so job lifetime and callback CPU selection matter. The `!CONFIG_PADATA` fallback still runs `thread_fn` synchronously for multithreaded jobs, which preserves semantics but removes parallelism.
