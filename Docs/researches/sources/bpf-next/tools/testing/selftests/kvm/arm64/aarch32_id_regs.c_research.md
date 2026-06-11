# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/aarch32_id_regs.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/aarch32_id_regs.c`
- Purpose: verifies that on AArch64-only systems, AArch32 ID register views are RAZ/WI or invariant-zero from both guest and userspace.
- Important symbols: `guest_main()`, `raz_wi_reg_ids[]`, `raz_invariant_reg_ids[]`, `test_user_raz_wi()`, `test_user_raz_invariant()`, `vcpu_aarch64_only()`.
- Dependencies/integration: uses KVM register access helpers (`vcpu_get_reg`, `vcpu_set_reg`, `__vcpu_set_reg`) and guest assertion/ucall framework.
- Risks: splits behavior into “write ignored but allowed” versus “write rejected with `EINVAL`”; the distinction is ABI-relevant and easy to regress.
- Study notes: `vcpu_aarch64_only()` gates execution based on `ID_AA64PFR0_EL1.EL0`; the guest path only checks reads, while userspace checks both get/set behavior.
