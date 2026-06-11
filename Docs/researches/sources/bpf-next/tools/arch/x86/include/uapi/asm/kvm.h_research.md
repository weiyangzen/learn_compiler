# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/kvm.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/kvm.h`
- Major x86 KVM userspace ABI header. It defines interrupt vectors, capability markers (`__KVM_HAVE_*`), register/state structs (`kvm_regs`, `kvm_sregs`, `kvm_fpu`, `kvm_xsave`, `kvm_xcrs`), MSR/CPUID exchange structs, vCPU event/debug state, nested VMX/SVM state, Xen HVM attributes, SEV/SNP commands, TDX commands, PMU filtering, and many x86-specific quirks and attribute IDs.
- Depends on Linux UAPI types/macros (`const.h`, `bits.h`, `types.h`, `ioctl.h`, `stddef.h`) and is the contract VMMs use with the kernel. Risk is strict ABI stability: many structs have flexible tails, embedded userspace pointers, packed bitfields, or capability-gated semantics; the `kvm_sync_regs` comment explicitly warns that some data is malicious/untrusted from KVM’s perspective. Best study path is by feature family: base vCPU state, nested virtualization, Xen, SEV/SNP, then TDX.
