# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/monitor_mwait_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/monitor_mwait_test.c`
Matrix test for MONITOR/MWAIT emulation vs faulting based on disabled quirks, `MSR_IA32_MISC_ENABLE.MWAIT`, and CPUID `MWAIT`. The guest toggles `MISC_ENABLE`, asserts whether CPUID follows based on `KVM_X86_QUIRK_MISC_ENABLE_NO_MWAIT`, executes safe `monitor`/`mwait`, and uses `GUEST_ASSERT_MONITOR_MWAIT` to decide whether `#UD` is expected. Host iterates all legal testcase bitmasks and reports via kselftest TAP output. Risks are combinatorial complexity and host feature dependence (`X86_FEATURE_MWAIT` required), but the behavioral matrix is clearly encoded.
