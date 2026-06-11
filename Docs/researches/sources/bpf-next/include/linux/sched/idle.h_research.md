# Research: sources/bpf-next/include/linux/sched/idle.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/idle.h`
Purpose: idle-task helpers and resched polling-bit management. It defines idle state categories and architecture-aware helpers for toggling `TIF_POLLING_NRFLAG`.
Key symbols: `enum cpu_idle_type`, `wake_up_if_idle()`, `current_set_polling_and_test()`, `current_clr_polling_and_test()`, `current_clr_polling()`.
Integration / risks / study notes: memory barriers after atomic bit ops are central; comments tie them to `resched_curr()`/IPI behavior. Behavior changes depending on `TIF_POLLING_NRFLAG` and instrumented atomic bitops support, so idle loop code must use these helpers rather than open-coding flag twiddles.
