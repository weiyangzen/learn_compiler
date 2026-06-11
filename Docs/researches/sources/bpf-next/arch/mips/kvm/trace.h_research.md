# Research: sources/bpf-next/arch/mips/kvm/trace.h

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/trace.h`
- Purpose: tracepoint definitions for MIPS KVM transitions, exits, COP0/HWR accesses, aux-state transitions, ASID/GuestID changes, and guest-mode change snapshots.
- Important symbols/config: event classes `kvm_transition`; events `kvm_enter`, `kvm_reenter`, `kvm_out`, `kvm_exit`, `kvm_hwr`, `kvm_aux`, `kvm_asid_change`, `kvm_guestid_change`, `kvm_guest_mode_change`; reason enums and symbolic printers.
- Dependencies/integration: consumed by `mips.c` and other KVM code through `trace_kvm_*` calls; `kvm_guest_mode_change` uses registration callbacks exported from `mips.c`.
- Risks/study notes: event reason constants are part of observability tooling expectations. `TRACE_INCLUDE_PATH .` / `TRACE_INCLUDE_FILE trace` means file placement/build wiring matters.
