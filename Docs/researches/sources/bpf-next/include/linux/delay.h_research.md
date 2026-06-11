# Research: sources/bpf-next/include/linux/delay.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/delay.h`
- Purpose: kernel delay/sleep API spanning busy-wait and scheduler-based sleeps.
- Important symbols/config: global calibration state `loops_per_jiffy`/`lpj_fine`; busy-wait helpers `udelay`, `mdelay`, `ndelay`; sleep helpers `msleep`, `usleep_range_state`, `usleep_range`, `usleep_range_idle`, `ssleep`, `fsleep`; `MAX_UDELAY_MS` and `USLEEP_RANGE_UPPER_BOUND`.
- Dependencies/integration: depends on architecture-specific `asm/delay.h`, scheduler task states, jiffies, and time-unit macros.
- Risks/study notes: the header itself warns against overusing `mdelay()`. `fsleep()` encodes policy: <=10us uses busy wait, mid-range uses `usleep_range`, long durations use `msleep`; behavior degrades when high-res timers are unavailable. `ndelay()` is only microsecond-granular underneath because it delegates to `udelay(DIV_ROUND_UP(x, 1000))`.
