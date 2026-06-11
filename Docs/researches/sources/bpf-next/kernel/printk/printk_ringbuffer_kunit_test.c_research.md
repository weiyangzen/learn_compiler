# Research: sources/bpf-next/kernel/printk/printk_ringbuffer_kunit_test.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/printk/printk_ringbuffer_kunit_test.c`
Purpose: KUnit stress test for data integrity and race safety of the lockless printk ringbuffer under concurrent writers plus a validating reader.

Important symbols/configuration: module parameter `runtime_ms` controls duration. `struct prbtest_rbdata` is the embedded payload format; `prbtest_writer()` generates records with repeated per-CPU characters, and `prbtest_reader()` validates sequence monotonicity and payload consistency. `DEFINE_PRINTKRB(test_rb, 8, 5)` creates a private test ringbuffer.

Dependencies: KUnit resource/actions, kthreads, timers, CPU masks, wait queues, random helpers, and the printk ringbuffer API.

Integration role: exercises the ringbuffer independently of the global printk instance, with one reader CPU and one writer thread per remaining online CPU. Uses `prb_init()` reinitialization to make repeated test runs safe.

Risks: the test intentionally ignores reserve failures, so it validates integrity rather than throughput/availability. It checks payload shape and ordering but does not verify every state transition or line-count path. Single-CPU environments weaken the concurrency coverage.

Study notes: the payload is self-describing (`size` plus NUL-terminated repeated byte), which makes corruption easy to detect. The reader blocks on a waitqueue conditioned by `prb_read_valid()`, so it also exercises the public sequence-based read API rather than internals.
