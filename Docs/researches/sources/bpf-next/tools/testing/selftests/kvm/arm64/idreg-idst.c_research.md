# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/idreg-idst.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/idreg-idst.c`
- Purpose: checks FEAT_IDST handling by accessing selected ID-space registers that should trap as `SYS64` instead of UNDEF.
- Important symbols: `sys64`/`undef` flags, `check_sr_read()` macro, handlers `guest_sys64_handler()` and `guest_undef_handler()`, `test_guest_feat_idst()`.
- Dependencies/integration: installs sync handlers for `ESR_ELx_EC_SYS64` and `ESR_ELx_EC_UNKNOWN`; gates on `ID_AA64MMFR2_EL1.IDS`.
- Risks: the test intentionally creates a VM “with no MTE, no SME, no CCIDX” only by default configuration; visible expectations are limited to trap class, not returned values.
- Study notes: this is a narrow trap-behavior test, not a register-value test.
