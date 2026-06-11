# Research: sources/bpf-next/arch/mips/include/asm/kvm_host.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/kvm_host.h`
Main MIPS KVM architecture header. It defines KVM one-reg CP0 IDs, VM/VCPU stats, guest CP0 register naming, TLB helpers/macros, `struct kvm_vcpu_arch`, `struct kvm_arch`, atomic guest-CP0 update helpers, a large macro-generated accessor framework for saved vs VZ hardware state, capability helpers for FPU/MSA, the callback vtable, and many KVM/MMU/TLB/timer/emulation entry points. Dependencies are broad: generic KVM headers, MIPS CP0/FPU/instruction headers, per-CPU state, timers, and config-specific blocks such as Loongson IPI support; integration-wise this is the architectural spine connecting VCPU state, CP0 virtualization, exit handling, MMIO emulation, and timer delivery. Risks/study notes: behavior splits sharply between software-saved and VZ hardware-backed guest state, the accessor macros are dense but central, and `kvm_is_ifetch_fault()` explicitly uses a heuristic that is not exact for MIPS16/microMIPS.
