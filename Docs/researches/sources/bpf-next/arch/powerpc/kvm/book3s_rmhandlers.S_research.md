# Research: sources/bpf-next/arch/powerpc/kvm/book3s_rmhandlers.S

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_rmhandlers.S`
- Purpose: low-physical-memory real-mode trampolines for PR KVM. It is the first code reached after guest exceptions when relocation is off.
- Important symbols/config: 32-bit `INTERRUPT_TRAMPOLINE` instances, `kvmppc_handler_skip_ins`, `kvmppc_entry_trampoline`, and the inclusion of `book3s_segment.S` for the heavy entry/exit logic. 32-bit and 64-bit builds diverge sharply.
- Dependencies/integration: uses PACA/shadow-vcpu state to decide whether an interrupt came from a KVM guest or ordinary Linux context, then hands control to `kvmppc_handler_trampoline_enter/exit`.
- Risks: the guest/non-guest discrimination path is minimal and entirely register/offset based. `KVM_GUEST_MODE_SKIP` is used to safely step over faulting loads during emulation support; mishandling that state would corrupt instruction restart.
- Study notes: treat this as the outer shell; most architectural save/restore work actually lives in `book3s_segment.S`.
