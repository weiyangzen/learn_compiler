# Research: sources/bpf-next/include/linux/timex.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timex.h`
- Purpose: kernel NTP/adjtimex tuning constants, entropy-source fallback, and adjtimex APIs.
- Important symbols: mode bits `ADJ_ADJTIME`, `ADJ_OFFSET_*`; entropy macro `random_get_entropy()`; PLL/FLL constants `SHIFT_PLL`, `SHIFT_FLL`, `MAXTC`, `MAXPHASE`, `MAXFREQ`; helpers/macros `shift_right`, `NTP_INTERVAL_*`; APIs `do_adjtimex()`, `do_clock_adjtime()`, `hardpps()`, `read_current_timer()`.
- Dependencies: UAPI timex, arch `asm/timex.h`, timing constants from `param.h`, compiler/types.
- Integration role: time discipline code, PPS handling, adjtimex syscalls, and `/dev/random` entropy collection use this contract.
- Risks/study notes: many numeric constants are algorithm-tuning parameters documented in comments, not arbitrary defines; `random_get_entropy()` must stay extremely cheap and arch overrides are expected where possible.
