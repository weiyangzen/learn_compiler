# Research: sources/bpf-next/include/linux/sched/nohz.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/nohz.h`
Purpose: interface between scheduler and NO_HZ / dynticks logic. It exposes idle-entry, timer-target, load-accounting, and remote wake helpers.
Key symbols: `nohz_balance_enter_idle()`, `get_nohz_timer_target()`, `calc_load_nohz_start()/remote()/stop()`, `wake_up_nohz_cpu()`.
Integration / risks / study notes: most functions compile to stubs without `CONFIG_NO_HZ_COMMON`, so callers get a stable API surface. Actual behavior affects load balancing and timer placement on tickless CPUs, but no policy logic is visible here.
