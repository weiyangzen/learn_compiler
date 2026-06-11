# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xcr0_cpuid_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xcr0_cpuid_test.c`
Purpose: validates that guest-supported XCR0 reported by CPUID is internally consistent and that `XSETBV` accepts exactly the supported feature mask. Important symbols: `ASSERT_XFEATURE_DEPENDENCIES`, `ASSERT_ALL_OR_NONE_XFEATURE`, `guest_code()` enabling `CR4.OSXSAVE`, and loops probing unsupported bits with `xsetbv_safe()`. Dependencies/integration: requires XSAVE support and uses guest-side `this_cpu_supported_xcr0()` plus XGETBV/XSETBV helpers. Risks/study notes: the test is specifically about architectural dependency coherence in the guest-visible XCR0 mask, not host XSAVE implementation depth; bundled features like AVX-512 and AMX are checked as all-or-none groups.
