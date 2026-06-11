# Research: sources/bpf-next/lib/ratelimit.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/ratelimit.c`
- Purpose: generic rate-limiting primitive implementing “at most `burst` events per `interval`”.
- Important symbols: `___ratelimit(struct ratelimit_state *rs, const char *func)`.
- Dependencies: `ratelimit_state` fields (`interval`, `burst`, `flags`, `rs_n_left`, `begin`, `lock`), `jiffies`, `raw_spin_trylock_irqsave`, `ratelimit_state_reset_miss()`, `ratelimit_state_inc_miss()`, and deferred printk.
- Integration role: shared kernel utility used by subsystems that want local ratelimit state instead of printk-global behavior.
- Risks: lockless fast-fail path may produce false positives around interval rollover by design; zero/negative configuration has special semantics and triggers warnings for likely uninitialized state.
- Study notes: if lock contention occurs, the function opportunistically decrements `rs_n_left` without resetting interval state; `RATELIMIT_MSG_ON_RELEASE` suppresses immediate “callbacks suppressed” emission.
