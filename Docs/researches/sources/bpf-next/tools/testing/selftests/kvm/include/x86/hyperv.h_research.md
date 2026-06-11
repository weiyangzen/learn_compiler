# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/hyperv.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/hyperv.h`
- Purpose: Hyper-V CPUID feature macros, MSR constants, hypercall numbers/status codes, low-level hypercall helpers, VP-assist/enlightenment structs, and test-page allocation interfaces.
- Dependencies/integration: builds on x86 processor helpers and is shared by Hyper-V, EVMCS, and nested-virt tests; guest code can invoke `vmcall`-based hypercalls and program Hyper-V synthetic state.
- Risks/study: the inline hypercall ABI is register- and clobber-sensitive; the helper returns exception vector separately from Hyper-V status, so tests need to validate both.
