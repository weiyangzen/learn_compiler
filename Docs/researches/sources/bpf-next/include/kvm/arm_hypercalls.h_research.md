# Research: sources/bpf-next/include/kvm/arm_hypercalls.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kvm/arm_hypercalls.h`
- Purpose: helper interface for handling guest ARM SMCCC/KVM hypercalls and exposing synthetic firmware registers.
- Important symbols/configuration: `kvm_smccc_call_handler()` is the main dispatcher; inline accessors `smccc_get_function()`, `smccc_get_arg1..3()`, and `smccc_set_retval()` read/write argument/result registers via `vcpu_get_reg()` / `vcpu_set_reg()`.
- Dependencies/integration: depends on `asm/kvm_emulate.h` register helpers and KVM `struct kvm_vcpu`/`struct kvm`.
- Risks: register conventions are hard-coded to x0-x3; callers must obey SMCCC ABI width/ordering outside this header.
- Study notes: the remaining declarations show this feature also surfaces state through `KVM_GET_ONE_REG`-style APIs (`kvm_one_reg`, fw reg helpers).
