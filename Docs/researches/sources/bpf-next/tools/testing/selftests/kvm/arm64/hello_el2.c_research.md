# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/hello_el2.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/hello_el2.c`
- Purpose: minimal EL2 guest smoke test for KVM running with `E2H=RES1`.
- Important symbols: `guest_code()` checks `CurrentEL`, `HCR_EL2.E2H`, `ID_AA64MMFR1_EL1.VH`, and `ID_AA64MMFR4_EL1.E2H0`; `main()` enables `KVM_ARM_VCPU_HAS_EL2`.
- Dependencies/integration: depends on `KVM_CAP_ARM_EL2`, `aarch64_vcpu_add()`, and guest sysreg helpers.
- Integration role: verifies a basic EL2 guest can run and that KVM exposes coherent architectural feature state.
- Risks: the test explicitly tolerates implementation-defined ID trapping behavior around FGT/E2H description, so assertions branch on `E2H0`.
- Study notes: this is a compact capability sanity check, useful as a baseline before more complex EL2 tests.
