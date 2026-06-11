# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xss_msr_test.c

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xss_msr_test.c`
- Purpose: verifies KVM handling of guest `MSR_IA32_XSS`, especially the currently-supported value space and save/restore-list membership expectations.
- Important symbols/config: `MSR_BITS` drives exhaustive single-bit testing across all 64 bits; `MSR_IA32_XSS` and `X86_FEATURE_XSAVES` gate the feature under test.
- Core flow: create a VM/vCPU, require host XSAVES support, confirm initial XSS is zero, then attempt `_vcpu_set_msr()` for each individual bit. Success is only tolerated if KVM reports the MSR in its save/restore list.
- Dependencies/integration: uses `kvm_util.h`, `vmx.h`, and selftest assertion helpers. It is a pure userspace KVM ioctl test with no guest payload.
- ABI/binary-relevant details: checks KVM’s `KVM_SET_MSRS` return convention where the return value identifies the faulting entry index or `last+1` on success.
- Risks: the test is intentionally future-sensitive; if KVM starts allowing non-zero XSS, the save/restore-list expectation becomes mandatory and may fail until both behaviors are updated together.
- Study notes: small but useful as a template for “unsupported today, maybe supported later” MSR tests.
