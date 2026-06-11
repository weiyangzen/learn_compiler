# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/processor.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/processor.c`
- Purpose: main ARM64 selftest architecture backend for page-table construction, vCPU init, exception dispatch, guest mode discovery, and VM/vGIC post-create hooks.
- Key symbols/config: page-table helpers (`pgd_index()`, `pud_index()`, `pmd_index()`, `pte_index()`, `addr_pte()`, `pte_addr()`), mapping functions (`virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`), vCPU setup (`aarch64_vcpu_setup()`), exception plumbing (`route_exception()`, `vm_init_descriptor_tables()`), feature helpers (`vm_supports_el2()`, `aarch64_get_supported_page_sizes()`), and SMCCC wrappers (`smccc_hvc()`, `smccc_smc()`).
- Dependencies/integration: central dependency point for `kvm_util.c`, `guest_modes.c`, ARM assembly handlers, and VGIC support. `kvm_arch_vm_post_create()` optionally enables MTE and configures a default vGICv3; `kvm_arch_vm_finalize_vcpus()` completes VGIC init.
- Risks/study notes: the code mixes guest-mode policy, MMU encoding, and runtime feature probing. LPA2 support is explicit and easy to study via `use_lpa2_pte_format()`. Exception routing depends on a guest-global pointer `exception_handlers` synchronized into the VM.
