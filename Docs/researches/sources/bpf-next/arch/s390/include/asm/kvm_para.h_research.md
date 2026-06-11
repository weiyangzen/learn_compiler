# Research: sources/bpf-next/arch/s390/include/asm/kvm_para.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kvm_para.h`
Implements KVM hypercall wrappers for s390 using `diag 0x500` and a register calling convention matching s390 ABI plus `r1` as hypercall number and `r7` as a sixth argument. Macro-generated `kvm_hypercall0`..`kvm_hypercall6` increment diag stats and invoke `__kvm_hypercall*`, while feature/hint queries all return fixed values (`available=1`, no feature bits, no paused flag). Integration is with paravirt guests and `asm/diag.h`; study risk is inline-asm register constraint correctness because the ABI is encoded entirely in macros.
