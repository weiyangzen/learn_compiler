# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/spinlock.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/spinlock.h`
- Purpose: standalone EL2 ticket spinlock for nVHE.
- Important symbols/config:
  `hyp_spinlock_t`, `hyp_spin_lock_init()`, `hyp_spin_lock()`, `hyp_spin_unlock()`, `hyp_spin_is_locked()`, `hyp_assert_lock_held()`.
- Dependencies/integration:
  uses LL/SC or LSE atomics via `ARM64_LSE_ATOMIC_INSN`; employed throughout pKVM/nVHE shared data structures.
- Risks:
  lock correctness is security-critical for shared EL2 metadata.
  debug assertion intentionally skips early bootstrap until protected mode is initialized.
- Study notes:
  clean minimal implementation; good reference for other EL2 code’s locking assumptions.
