# Research: sources/bpf-next/include/linux/hwspinlock.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hwspinlock.h`
Purpose: public API for hardware-backed spinlocks shared across CPUs/cores/processors. Important symbols: registration/request/free calls, low-level mode-aware `__hwspin_*` functions, and the inline timeout/trylock/unlock wrappers for plain, IRQ, IRQ-save, raw, and atomic usage. Dependencies/integration: integrates device-tree lookup, devm helpers, and scheduler/preemption semantics; clients use it to serialize access over hardware interconnect locks rather than local spinlocks. Risks/study notes: `RAW` mode explicitly allows sleeping/time-consuming work under the hardware lock but requires external deadlock avoidance; `!CONFIG_HWSPINLOCK` mostly degrades to success/no-op or `ERR_PTR(-ENODEV)`, which means callers often compile away cleanly; lock/unlock mode pairing must match.
