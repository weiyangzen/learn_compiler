# Research: sources/bpf-next/arch/riscv/include/asm/kvm_gstage.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_gstage.h`
Declares guest-stage MMU state (`struct kvm_gstage`), mapping descriptions, GPA geometry helpers, and APIs for mapping/splitting/unmapping/write-protecting guest memory. Dependencies are KVM types and HGATP geometry from `csr.h`; study notes are the xlen-dependent index width and the translation from `pgd_levels` to guest-stage mode (`SV32X4/SV39X4/...`).
