# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/vmx.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/vmx.h`
- Purpose: Intel VMX helper header with VM-execution control bits, VMCS field encodings, VMX instruction wrappers (`vmxon`, `vmlaunch`, `vmread`, etc.), VMX page containers, and EPT/VMX setup APIs.
- Dependencies/integration: builds on kernel `asm/vmx.h`, x86 processor/APIC helpers, and EVMCS support; nested-VMX tests use it to construct and drive VMCS state directly.
- Risks/study: VMCS field values and instruction wrappers are hardware-ABI definitions; the EVMCS indirection means callers must understand whether operations are touching hardware VMCS or the enlightened software mirror.
