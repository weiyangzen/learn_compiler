# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/private_mem_kvm_exits_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/private_mem_kvm_exits_test.c`
Purpose: verifies that private accesses in protected VMs exit as `KVM_EXIT_MEMORY_FAULT` when the target memslot is deleted or not marked private-capable. Important symbols: fixed GPA/GVA constants, `guest_repeatedly_read()`, `run_vcpu_get_exit_reason()`, and the two focused scenarios `test_private_access_memslot_deleted()` and `test_private_access_memslot_not_private()`. Dependencies/integration: uses protected VM type, `vm_userspace_mem_region_add()`, `vm_mem_set_private()`, and inspects `run->memory_fault.{flags,gpa,size}`. Risks/study notes: it is a narrow ABI regression test for exit semantics, not data correctness; thread timing matters in the deletion case because the memslot is removed while the vCPU is running.
