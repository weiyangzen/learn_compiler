# Research: sources/bpf-next/tools/testing/selftests/kvm/include/userfaultfd_util.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/userfaultfd_util.h`
- Purpose: demand-paging/userfaultfd test scaffolding, defining reader-thread arguments/descriptors and setup/teardown APIs around an external per-page handler callback.
- Dependencies/integration: uses `linux/userfaultfd.h`, `pthread`, and `test_util.h`; tests can bolt UFFD-based paging onto guest memory ranges with configurable delay/readers. Risk/study: the API is thread-heavy and intentionally asynchronous, so lifetime ordering of pipes, reader threads, and `uffd` descriptors is the main thing to trace.
