# Research: sources/bpf-next/drivers/ptp/ptp_kvm_arm.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_kvm_arm.c`
- Purpose: ARM-specific capability layer for the generic KVM virtual PTP clock.
- Important symbols/config: `kvm_arch_ptp_init()` checks `kvm_arm_hyp_service_available(ARM_SMCCC_KVM_FUNC_PTP)` and converts missing service support to `-EOPNOTSUPP`; `kvm_arch_ptp_get_clock()` delegates to `kvm_arch_ptp_get_crosststamp()`.
- Dependencies: ARM SMCCC/KVM hypervisor service discovery and an architecture-provided `kvm_arch_ptp_get_crosststamp()` implementation.
- Integration role: thin arch hook consumed by `ptp_kvm_common.c`; it only answers “is the service available?” and “fetch clock now”.
- Risks: no local fallback path exists; if the hypervisor advertises no PTP service, the whole common driver refuses to load.
- Study notes: this file is intentionally minimal; the interesting lifetime and PTP class registration logic lives in the common file.
