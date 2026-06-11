# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/processor.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/processor.c`
- Purpose: main x86 selftest architecture layer for VM/vCPU initialization, page-table construction, CPUID/MSR/state management, exception routing, dump helpers, TDP setup, guest address limits, and assorted x86-specific utilities.
- Important symbols/config: global host feature flags, descriptor-table setup via `vm_init_descriptor_tables()`, page-table builders `virt_arch_pgd_alloc()`, `__virt_pg_map()`, `virt_map_level()`, TDP helpers `vm_enable_tdp()` / `tdp_map()` / `tdp_identity_map_*()`, vCPU init paths `vm_arch_vcpu_add()` / `vcpu_init_cpuid()` / `vcpu_init_sregs()` / `vcpu_init_xcrs()`, exception dispatch `route_exception()`, state migration `vcpu_save_state()` / `vcpu_load_state()`, hypercall helpers, and address-limit logic `vm_compute_max_gfn()`.
- Dependencies/integration/risk/study notes: this is the x86 backbone tying together sparsebit tracking, KVM ioctls, SEV/SVM/VMX/PMU/SMM helpers, descriptor assembly stubs, and guest global synchronization. Risks are high because many subsystems meet here: protected-guest restrictions, CPUID cache coherence, page-table-level assumptions, hugepage/tdp interactions, and arch_prctl-based XSAVE permission ordering. Study in slices: exception/IDT path, MMU mapping path, then vCPU creation/state APIs.
