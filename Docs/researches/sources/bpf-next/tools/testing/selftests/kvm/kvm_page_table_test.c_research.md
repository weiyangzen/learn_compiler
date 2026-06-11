# Research: sources/bpf-next/tools/testing/selftests/kvm/kvm_page_table_test.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/kvm_page_table_test.c`
- Purpose: stress KVM page-table lifecycle across three phases: initial mapping creation, mapping updates under dirty logging, and mapping readjustment/coalescing after dirty logging is disabled.
- Key symbols/config: `enum test_stage`, shared `struct test_args`, guest global `guest_test_stage`, and semaphores `test_stage_updated` / `test_stage_completed` coordinate host and multiple vCPU threads. `guest_code()` performs read/write patterns tailored to backing type (`VM_MEM_SRC_ANONYMOUS`, THP, HUGETLB).
- Dependencies/integration: heavily uses selftest infra from `kvm_util.h`, `guest_modes.h`, `ucall_common.h`, and architecture-specific `vcpu_args_set()` / `_vcpu_run()`. `pre_init_before_test()` creates the VM, adds a dedicated memslot, maps GVA->GPA, exports globals to the guest, and sizes the region based on guest mode and host backing granularity.
- Risks/study notes: correctness depends on stage ordering, semaphores, and shared globals crossing host/guest boundaries. The interesting failure mode is stale TLB/page-table state during `KVM_ADJUST_MAPPINGS`; the test is performance-observable too via per-stage timing logs.
