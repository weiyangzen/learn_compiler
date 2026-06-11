# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/userspace_msr_exit_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/userspace_msr_exit_test.c`
Purpose: large test matrix for userspace MSR exits, MSR filtering, permission bitmaps, emulator-vs-native handling, and flag validation. Important symbols: `filter_allow`, `filter_deny`, `filter_fs`, `filter_gs`, guest helpers `test_{rd,wr}msr()` and emulation-prefixed variants, GP fixup handlers, and harness tests for allow/deny/permission/flag scenarios. Dependencies/integration: requires `KVM_CAP_X86_USER_SPACE_MSR` and `KVM_CAP_X86_MSR_FILTER`, inspects `run->msr.{index,data,error,reason}`, and uses both unknown and filter-triggered exit reasons. Risks/study notes: this file doubles as ABI documentation for MSR interception behavior, including emulator participation, filter bitmaps, and ioctl flag validation; subtlety comes from mixing known MSRs, unsupported MSRs, and fabricated indices.
