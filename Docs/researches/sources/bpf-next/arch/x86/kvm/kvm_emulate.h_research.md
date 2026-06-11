# Research: sources/bpf-next/arch/x86/kvm/kvm_emulate.h

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/kvm_emulate.h`
- Purpose: shared x86 instruction emulator interface and context definition for KVM.
- Important symbols/configuration: `struct x86_exception` carries fault injection metadata; `struct x86_instruction_info` is the decoder-to-intercept contract; `struct x86_emulate_ops` defines the callback surface for memory, registers, segments, control/debug/MSR access, I/O, intercepts, CPUID, SMM, XCRs, and address validation; `struct operand` and `struct x86_emulate_ctxt` hold decoded instruction state, caches, and lazy GPR shadow copies; return codes like `X86EMUL_PROPAGATE_FAULT`, `X86EMUL_IO_NEEDED`, and `X86EMUL_INTERCEPTED` define emulator control flow.
- Dependencies: includes descriptor definitions and FPU types; nearly every x86 KVM backend must implement some subset of `x86_emulate_ops`.
- Integration role: the core contract between decoder/emulator logic and VMX/SVM/KVM runtime. It is the abstraction layer that lets KVM emulate intercepted instructions against guest architectural state without hard-wiring backend details.
- Risks: this is effectively an internal ABI. Callback semantics are strict, especially around “standard” vs “emulated” memory, fault propagation, and register caching. The context contains compact bitfields and unions that are easy to misuse if code assumes wrong operand type/size/mode.
- Study notes: start with `x86_emulate_ops`, then `x86_emulate_ctxt`, then the tiny inline helpers `reg_read()` / `reg_write()`. Those three pieces explain most caller obligations and emulator behavior.
