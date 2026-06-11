# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/private_mem_conversions_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/private_mem_conversions_test.c`
Purpose: tests explicit shared/private memory conversion flows for protected VMs, including host-visible effects, guest-visible effects, `PUNCH_HOLE`, and multi-vCPU / multi-memslot coverage. Important symbols: `BASE_DATA_GPA`, `PER_CPU_DATA_SIZE`, sync enums `SYNC_SHARED`/`SYNC_PRIVATE`, `guest_map_{shared,private}()`, `guest_test_explicit_conversion()`, `guest_test_punch_hole()`, and host-side `handle_exit_hypercall()` that services `KVM_HC_MAP_GPA_RANGE`. Dependencies/integration: uses protected-VM shape (`KVM_X86_SW_PROTECTED_VM`), guest memfd helpers, memory attributes (`KVM_MEMORY_ATTRIBUTE_PRIVATE`), and selftest threading to run one worker per vCPU. Risks/study notes: the test is intentionally destructive for private pages, assumes shared-by-default memory, and checks subtle backing-store semantics such as zero-fill after realloc and persistence of guest_memfd after VM teardown.
