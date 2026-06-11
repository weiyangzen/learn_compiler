# Research: sources/bpf-next/arch/arm64/kvm/Makefile

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kvm/Makefile`
Purpose: build orchestration for the arm64 KVM subtree. It aggregates the main object list, optional PMU/PAUTH/PTDUMP/tracing objects, always builds `hyp/`, and generates `hyp_constants.h` from `hyp/hyp-constants.c` through an intermediate assembly file consumed by the normal objects. Dependencies are `virt/kvm/Makefile.kvm`, the local include path, config flags, and the generated constant header. Risk: the generated hyp constants are effectively an interface between host and EL2 code, so build-order or format mistakes can break both sides.
