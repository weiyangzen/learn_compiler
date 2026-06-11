# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/kvm-uuid.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/kvm-uuid.c`
- Purpose: verifies KVM’s vendor hypervisor UID SMCCC response matches the hardcoded expected UUID words.
- Important symbols: four `ARM_SMCCC_VENDOR_HYP_UID_KVM_REG_*` constants and `guest_code()` calling `ARM_SMCCC_VENDOR_HYP_CALL_UID_FUNC_ID`.
- Dependencies/integration: uses SMCCC guest helper and KVM guest execution loop.
- Risks: constants are intentionally duplicated locally to detect breakage in shared headers or implementation; even “cleanup” refactors would defeat the test’s purpose.
- Study notes: very small but ABI-sensitive; it protects a stable external identifier.
