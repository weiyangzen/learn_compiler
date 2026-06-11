# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/set_boot_cpu_id.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/set_boot_cpu_id.c`
Purpose: validates `KVM_SET_BOOT_CPU_ID` semantics for valid/invalid BSP IDs and for the “busy” state once vCPUs exist or have run. Important symbols: `guest_bsp_vcpu()`, `guest_not_bsp_vcpu()`, `test_set_invalid_bsp()`, `test_set_bsp_busy()`, and `create_vm()` which sets the BSP before adding vCPUs. Dependencies/integration: uses guest BSP detection via `get_bsp_flag()`, raw `__vm_ioctl()` checks for `EINVAL`/`EBUSY`, and staged UCALL-driven guest execution. Risks/study notes: ordering is central; the test explicitly documents that BSP must be chosen before vCPU creation and that changing it later should fail even after a vCPU terminates.
