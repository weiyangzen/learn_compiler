# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/set_id_regs.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/set_id_regs.c`
Purpose: arm64 KVM selftest for writable ID/system registers, covering userspace writes, guest-visible reads, and vCPU reset preservation. Important symbols: `reg_ftr_bits`, `test_feature_reg`, `test_regs[]`, `get_safe_value()`, `get_invalid_value()`, `test_vm_ftr_id_regs()`, `test_guest_reg_read()`, `test_reset_preserves_id_regs()`, plus MPAM/MTE special cases. Dependencies/integration: relies on `kvm_util.h`, `processor.h`, `test_util.h`, Linux bitfield helpers, `KVM_ARM_GET_REG_WRITABLE_MASKS`, and `KVM_CAP_ARM_WRITABLE_IMP_ID_REGS`; guest uses `GUEST_SYNC` to compare host-programmed values against guest reads. Risks/study notes: safety rules are field-specific and partly signed, so `FTR_*` semantics matter; mutable fields like `ID_AA64PFR0_EL1.GIC` require post-read normalization via `reset_mutable_bits()`; some paths intentionally expect host canonicalization instead of exact writeback.
