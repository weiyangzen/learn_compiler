# Research: sources/bpf-next/tools/testing/selftests/kvm/access_tracking_perf_test.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/access_tracking_perf_test.c`
- Purpose: KVM performance test for guest memory access tracking, comparing normal access versus access after aging via `page_idle` or multigenerational LRU.
- Important symbols/config: global `iteration`/`iteration_work` synchronization, `overlap_memory_access`, `idle_pages_warn_only`, `use_lru_gen`, `test_pages`, `struct test_params`, and helper paths into `/proc/self/pagemap` and `/sys/kernel/mm/page_idle/bitmap`.
- Dependencies/integration: uses KVM selftest libs (`memstress`, `guest_modes`, `ucall_common`, `kvm_util`) and cgroup/MGLRU helpers (`cgroup_util.h`, `lru_gen_util.h`); optionally runs inside a memory cgroup via `cg_run()`.
- Integration role: creates a memstress VM, starts vCPU threads, times write/read passes, then re-runs after memory aging to quantify access-tracking cost.
- Risks: results depend on host MM behavior and are explicitly lossy; nested virtualization, NUMA balancing, TLB effects, pagevec/LRU timing, and CAP_SYS_ADMIN requirements can all weaken correctness checks.
- Study notes: `pageidle_mark_vcpu_memory_idle()` and `lru_gen_mark_memory_idle()` implement two different aging backends; `access_tracking_unreliable()` explains when the test downgrades failures to warnings.
