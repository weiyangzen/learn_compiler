# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_asm.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_asm.h`
Shared KVM constants for PowerPC assembly/C boundaries. It defines helper asm load/store macros, fixed VCPU size/alignment, BookE and Book3S interrupt vector numbers/priorities, guest-mode constants, resume flags, and opcode masks like `PO_XOP_OPCODE_MASK`. Integration role is stable numeric coordination between real-mode/assembly handlers and C-side KVM logic. Risk/study note: many values are architectural trap encodings, so accidental drift breaks guest entry/exit in non-obvious ways.
