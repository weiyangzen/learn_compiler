# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/userfaultfd_util.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/userfaultfd_util.c`
- Purpose: helper for KVM demand-paging tests using `userfaultfd`, with one or more reader threads that service page-fault events via a caller-provided handler.
- Important symbols/config: guarded by `#ifdef __NR_userfaultfd`; `uffd_setup_demand_paging()`, `uffd_stop_demand_paging()`, thread entry `uffd_handler_thread_fn()`, `UFFDIO_REGISTER_MODE_MINOR` vs missing-fault mode, epoll-based multiplexing of uffd and shutdown pipes.
- Dependencies/integration/risk/study notes: integrates with memstress/demand-paging tests; relies on Linux `userfaultfd`, epoll, pthreads, and external `uffd_handler_t`. Risks are Linux-kernel feature dependence, thread/FD cleanup complexity, and handler correctness being entirely delegated to the caller. Study the expected ioctl mask check to see how mode-specific assumptions are enforced.
