# Research: sources/bpf-next/arch/x86/kvm/kvm-asm-offsets.c

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/kvm-asm-offsets.c`
- Purpose: emits assembler-visible structure offsets for KVM’s low-level assembly paths.
- Important symbols/configuration: under `CONFIG_KVM_AMD`, exports offsets for `vcpu_svm` fields such as `vcpu.arch.regs`, `current_vmcb`, `spec_ctrl`, `vmcb01`, and nested save-area metadata; under `CONFIG_KVM_INTEL`, exports `vcpu_vmx.spec_ctrl`.
- Dependencies: uses `linux/kbuild.h` macros and includes SVM/VMX headers to access structure definitions.
- Integration role: build-time tooling only. The generated offsets are consumed by assembly code that cannot use C structure accessors directly.
- Risks: any structure layout changes in VMX/SVM code must keep this generator in sync or assembly code will silently break.
- Study notes: small file, but important ABI boundary between C and hand-written assembly.
