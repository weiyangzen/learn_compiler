# Research: sources/bpf-next/tools/testing/selftests/kvm/demand_paging_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/demand_paging_test.c`
Purpose: performance/behavior test for guest demand paging via userfaultfd missing or minor faults. Important symbols: `handle_uffd_page_request()`, `test_params`, `prefault_mem()`, `run_test()`, and integration with the `memstress` framework’s per-vCPU regions and worker threads. Dependencies/integration: uses `userfaultfd_util.h`, `memstress.h`, `guest_modes.h`, backing-source helpers, and optional multi-reader UFFD setups. Risks/study notes: duplicate `UFFDIO_COPY`/`UFFDIO_CONTINUE` races are explicitly tolerated via `EEXIST`; MINOR mode requires shared backing and pre-faulted alias memory; results are throughput-oriented and sensitive to `single_uffd`, overlapping accesses, reader count, and injected handler delay.
