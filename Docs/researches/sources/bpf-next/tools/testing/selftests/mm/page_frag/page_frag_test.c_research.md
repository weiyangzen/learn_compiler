# Research: sources/bpf-next/tools/testing/selftests/mm/page_frag/page_frag_test.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/page_frag/page_frag_test.c`
- Purpose/integration: kernel module that stress-tests page-fragment allocation/free behavior using a producer kthread, a consumer kthread, and a `ptr_ring`; the module’s `init` path runs the test and returns `-EAGAIN` after cleanup so it does not stay loaded.
- Key points: tunables are module params `nr_test`, `test_align`, `test_alloc_len`, `test_push_cpu`, and `test_pop_cpu`; core logic is `page_frag_push_thread()` using `page_frag_alloc[_align]`, `page_frag_pop_thread()` using `page_frag_free()`, and timeout/progress monitoring in `page_frag_test_init()`; dependencies are in-kernel APIs `page_frag_cache`, `ptr_ring`, `kthread_create_on_cpu`, and completions; risks/study notes: `test_pushed`, `test_popped`, and `force_exit` are shared without strong synchronization, so the test mixes allocator validation with concurrency assumptions.
