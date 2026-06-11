# Research: sources/bpf-next/drivers/cpuidle/poll_state.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/poll_state.c`
- Purpose: Implements the generic polling idle state and a helper to install it as state 0 in a driver.
- Important symbols/config: `poll_idle()` spins with interrupts enabled until reschedule or `cpuidle_poll_time()` expires, then marks `dev->poll_time_limit`; `cpuidle_poll_state_init()` fills metadata and flags `CPUIDLE_FLAG_POLLING`.
- Dependencies: scheduler polling APIs, cpuidle core poll-time calculation, local clock.
- Integration role: provides the canonical busy-poll state that governors like haltpoll/menu/TEO reason about.
- Risks/study notes: poll limit is cached per device and reset elsewhere when state-disable sysfs changes; the loop intentionally alternates `cpu_relax()` with time checks to reduce overhead.
