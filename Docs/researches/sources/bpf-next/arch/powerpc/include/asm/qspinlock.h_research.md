# Research: sources/bpf-next/arch/powerpc/include/asm/qspinlock.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/qspinlock.h`
Purpose: PowerPC queued spinlock implementation front-end, including fast-path trylock/unlock and tuning knobs.

Important symbols/configuration: architecture tuning macros (`_Q_SPIN_EH_HINT`, `_Q_SPIN_TRY_LOCK_STEAL`, `_Q_SPIN_SPEC_BARRIER`, `_Q_SPIN_MISO*`), lock-state helpers, trylock implementations with/without stealing, `queued_spin_lock()`, and release-store unlock.

Dependencies: `arch_spinlock_t` layout from `qspinlock_types.h`, paravirt hooks, and PowerPC acquire/release semantics plus LL/SC instructions.

Integration role: supplies the arch-specific fast path and policy choices used by generic qspinlock infrastructure.

Risks: correctness depends on exact bitfield protocol in `lock->val`; trylock stealing deliberately bypasses strict FIFO fairness. Performance knobs are compile-time only, so unused paths may rot.

Study notes: owner CPU ID is encoded into the lock word on acquisition; PPC64 uses an `EH=1` reservation hint on LL/SC for acquisition-related accesses.
