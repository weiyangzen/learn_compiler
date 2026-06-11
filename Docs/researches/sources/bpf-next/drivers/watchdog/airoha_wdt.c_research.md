# Research: sources/bpf-next/drivers/watchdog/airoha_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/airoha_wdt.c`
- Purpose: platform watchdog driver for Airoha EN7581, implemented as a special use of timer3 MMIO registers.
- Important symbols/config: control bits in `TIMER_CTRL`, load/current value registers, reload bit `WDT_RLD`, module params `heartbeat` and `nowayout`. `struct airoha_wdt_desc` stores MMIO base and derived watchdog clock.
- Hardware behavior: `start` enables timer, watchdog, and interrupt bits, then writes `timeout * wdt_freq` to the load register. `ping` sets reload. `get_timeleft` divides the current counter by the watchdog frequency.
- Dependencies/integration: DT-compatible `"airoha,en7581-wdt"`, bus clock via `devm_clk_get_enabled("bus")`, watchdog core registration, and suspend/resume PM ops that stop/restart the active watchdog.
- Risks: `max_timeout` is derived from a 32-bit field and bus clock rate; the comment’s “28 seconds” example is hardware-specific, so actual max depends on runtime clocking. `set_timeout` restarts hardware if already active, which can transiently alter countdown state.
- Study notes: this is a straightforward framework-style MMIO watchdog; the main hardware quirk is that watchdog frequency is half the bus clock.
