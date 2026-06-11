# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic.h

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic.h`
Primary VGIC interface/header: constants for affinity/sysreg/ITS encodings, helper predicates/macros, small inline state helpers, shared structs (`vgic_vmcr`, ITS structs, `ap_list_summary`), and the cross-file API surface for VGIC v2/v3/v4/v5, ITS, and nested support. It ties KVM VGIC C files to architecture register layouts and userspace ABI encodings; many inline helpers here directly shape behavior in `vgic.c` and backend files. Risk is that small-looking helpers encode architectural rules (pending semantics, LR counts, guest VTR filtering, direct IRQ support), so this header is worth reading as the semantic map before backend code.
