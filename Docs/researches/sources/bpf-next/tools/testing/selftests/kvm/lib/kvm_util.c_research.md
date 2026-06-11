# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/kvm_util.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/kvm_util.c`
- Purpose: core KVM selftest framework for VM/vCPU lifecycle, memslot management, guest VA/GPA mapping, capability checks, dirty-ring/stats helpers, IRQ helpers, and global selftest initialization.
- Key symbols/config: VM creation path (`____vm_create()`, `__vm_create()`, `__vm_create_with_vcpus()`), memory region machinery (`vm_mem_add()`, `vm_userspace_mem_region_add()`, `vm_mem_region_set_flags()`), vCPU creation (`__vm_vcpu_add()`), mapping helpers (`virt_map()`, `addr_gpa2hva()`, `addr_hva2gpa()`, `addr_gva2hva()`), capability/stat helpers, and constructor `kvm_selftest_init()`.
- Dependencies/integration: this is the hub that all tests and arch backends plug into. It delegates arch-specific behavior through weak hooks like `kvm_arch_vm_post_create()`, `virt_arch_pg_map()`, `vm_arch_vcpu_add()`, and `ucall_init()` flows.
- Risks/study notes: this file carries a lot of policy and compatibility logic: memfd/private memory support, guest memfd handling, page-table sizing heuristics, host signal trapping, and stats FD caching. `vm_mem_add()` is explicitly marked as needing refactor; that is a genuine maintenance hotspot.
