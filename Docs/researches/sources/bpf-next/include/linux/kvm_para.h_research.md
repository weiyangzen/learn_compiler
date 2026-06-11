# Research: sources/bpf-next/include/linux/kvm_para.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/kvm_para.h`
Tiny paravirt helper header exposing `kvm_para_has_feature()` and `kvm_para_has_hint()`, both wrappers over arch-provided feature/hint bitmasks from `uapi/linux/kvm_para.h`. Its role is to give generic/driver code a stable way to test KVM guest features without knowing arch storage details.

Dependency is almost entirely on arch hooks (`kvm_arch_para_features()`, `kvm_arch_para_hints()`). Study note: behavior is only as complete as the architecture implementation; this file itself contains no fallback logic.
