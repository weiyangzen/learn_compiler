# Research: sources/bpf-next/drivers/watchdog/txx9wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/txx9wdt.c`
TXx9 SoC watchdog built on timer registers from `asm/txx9tmr.h`, using the IM bus clock and a fixed divider to derive `WD_TIMER_CLK` and `WD_MAX_TIMEOUT`. Key code is `txx9wdt_start()` programming compare, divider, interrupt-clear, mode, and watchdog enable under a global spinlock; `set_timeout()` immediately restarts hardware; and probe acquires/enables `imbus_clk`, maps the timer resource, validates module-param timeout, and registers a single static watchdog device. Integration is old-style platform registration plus clock framework; risks are static global hardware pointers/state and restart-on-timeout-change behavior that assumes stop/start is always safe.
