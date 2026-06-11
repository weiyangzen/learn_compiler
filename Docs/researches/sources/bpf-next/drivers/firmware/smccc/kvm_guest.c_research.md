# Research: sources/bpf-next/drivers/firmware/smccc/kvm_guest.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/smccc/kvm_guest.c`
- Purpose: discovers KVM hypervisor SMCCC vendor services and optionally target CPU implementation metadata.
- Important symbols: bitmap `__kvm_arm_hyp_services`, `kvm_init_hyp_services()`, `kvm_arm_hyp_service_available()`, ARM64-only `kvm_arm_target_impl_cpu_init()`.
- Dependencies/integration: uses SMCCC vendor hypervisor UUID/calls, PSCI version encoding macros for version parsing, and arch hooks `kvm_arch_init_hyp_services()` / `cpu_errata_set_target_impl()`.
- Behavior: if hypervisor UUID matches KVM, queries feature bitmap, publishes it, and on ARM64 optionally allocates per-target CPU implementation descriptors from memblock based on vendor-discovered counts/records.
- Risks: feature discovery is early-init and immutable; ARM64 target CPU path trusts firmware counts and record format, though it does validate version major and success returns.
- Study notes: this is guest-side discovery only; it does not implement the services themselves.
