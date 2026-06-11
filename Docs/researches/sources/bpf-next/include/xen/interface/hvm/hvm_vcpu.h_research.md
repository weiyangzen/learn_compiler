# Research: sources/bpf-next/include/xen/interface/hvm/hvm_vcpu.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/hvm/hvm_vcpu.h`
Purpose: describes initial HVM vCPU register context for x86 32-bit and 64-bit startup. Important symbols are `struct vcpu_hvm_x86_32`, `struct vcpu_hvm_x86_64`, `struct vcpu_hvm_context`, and `VCPU_HVM_MODE_{32B,64B}`; it depends on `../xen.h` and serves as boot/setup ABI between toolstack/hypervisor and guest CPU state initialization. Risks/study notes: segment `_ar` bit layout is explicitly documented and ABI-significant, `efer` use is constrained in 32-bit mode, and compatibility mode must use the 32-bit struct rather than `VCPU_HVM_MODE_64B`.
