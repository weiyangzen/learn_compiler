# Research: sources/bpf-next/arch/powerpc/kvm/book3s_interrupts.S

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_interrupts.S`
- Purpose: PR-KVM highmem wrapper around guest entry/exit for `__kvmppc_vcpu_run`. It saves host nonvolatile state, copies guest live state into the shadow-vcpu area for real-mode code, then loops on exit handling.
- Important symbols/config: `__kvmppc_vcpu_run`, `kvm_start_entry`, `kvm_start_lightweight`, `kvm_loop_lightweight`, `kvm_loop_heavyweight`; macros depend on `CONFIG_PPC_BOOK3S_64/32` and ELF ABI v2 naming.
- Dependencies/integration: calls `kvmppc_copy_to_svcpu`, `kvmppc_entry_trampoline`, `kvmppc_copy_from_svcpu`, and finally `kvmppc_handle_exit_pr`. On 64-bit it also manages guest-visible `SPRG3` and the dcbz32 restore flag in PACA/HSTATE.
- Risks: state is split across stack frame, vcpu, and shadow-vcpu; mismatches between “lightweight” and “heavyweight” loop reentry paths would be hard to diagnose. Endianness-sensitive `SPRG3` shared-page access is easy to misread.
- Study notes: this file is the bridge between C `vcpu_run` and the lowmem real-mode trampoline; it is short, but every saved register feeds later assembly.
