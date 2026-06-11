# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/external_aborts.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/external_aborts.c`
- Purpose: validates arm64 userspace injection and delivery of external data aborts and SError conditions, including MMIO aborts, NISV behavior, S1PTW aborts, EASE routing, and AMO/EL2 interactions.
- Important symbols: `MMIO_ADDR`, `EXPECTED_SERROR_ISS`, `vm_create_with_dabt_handler()`, `vcpu_inject_sea()`, `vcpu_inject_serror()`, targeted guest snippets such as `test_mmio_abort_guest()`, `test_serror_guest()`, `test_s1ptw_abort_guest()`.
- Dependencies/integration: uses KVM vCPU events UAPI, `KVM_CAP_ARM_NISV_TO_USER`, system-register inspection, custom exception handlers, and direct PTE corruption for S1PTW testing.
- Integration role: each top-level `test_*()` creates a dedicated VM/vCPU, injects pending exceptions or malformed mappings, and checks guest-visible ESR/FAR/PC semantics.
- Risks: many checks are feature-gated by host/guest RAS or DF2 support; exception routing depends on architectural details like masking and `SCTLR2_EL1.EASE`.
- Study notes: `__vcpu_run_expect()` is the common host-side expectation helper; the separation between “unexpected_*_handler” and “expect_*_handler” clarifies intended fault paths.
