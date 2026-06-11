# Research: sources/bpf-next/arch/x86/kernel/pvclock.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/pvclock.c`
- Purpose: common paravirtual clock readout code for KVM/Xen-style pvclock sources, including watchdog touch logic and vsyscall time-info plumbing.
- Important symbols/config: `pvclock_set_flags()`, `pvclock_tsc_khz()`, `pvclock_touch_watchdogs()`, `pvclock_resume()`, `pvclock_read_flags()`, `pvclock_clocksource_read()`, `pvclock_clocksource_read_nowd()`, `pvclock_read_wallclock()`, `pvclock_set/get_pvti_cpu0_va()`.
- Dependencies/integration: relies on pvclock versioned read protocol, ordered TSC reads, watchdog subsystems, VDSO/vclock state, and a global monotonicity clamp via `last_value`.
- Risks: monotonicity correction trades exactness for “never go backwards” on unstable TSC pvclock sources. `PVCLOCK_GUEST_STOPPED` handling mutates shared flags and triggers watchdog resets.
- Study notes: `__pvclock_clocksource_read()` is the core: stable-TSC fast path, otherwise atomic global floor.
