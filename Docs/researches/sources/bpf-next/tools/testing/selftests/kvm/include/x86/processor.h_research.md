# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/processor.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/processor.h`
- Purpose: main x86 processor/test helper header. It defines CPU-feature/property packing over CPUID, xstate/XCR masks, many control-register/MSR/segment helpers, safe exception-wrapped asm (`KVM_ASM_SAFE*`), save/restore APIs, CPUID editing helpers, page-table/MMU helpers, hypercall wrappers, timing/delay helpers, and guest exception frame/handler interfaces.
- Dependencies/integration: this is the x86 equivalent of the arm64 processor hub, layered on `kvm_util.h` and `ucall_common.h`; nearly every x86 selftest depends on it for guest-side inline asm and host-side CPUID/MSR manipulation.
- Risks/study: much of the code is ABI- and microarchitecture-sensitive. Review the “safe asm” convention carefully: it uses fixed scratch registers (`r9`-`r11`) plus a magic exception protocol, which is powerful but easy to misuse in inline-asm-heavy guest tests.
