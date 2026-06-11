# Research: sources/bpf-next/drivers/ssb/driver_extif.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_extif.c`
- Purpose: driver for the SSB EXTIF core, covering low-level register access, optional serial probing, timing setup, watchdog, and GPIO helpers.
- Important symbols: `ssb_extif_serial_init`, `ssb_extif_timing_init`, `ssb_extif_get_clockcontrol`, `ssb_extif_watchdog_timer_set*`, `ssb_extif_gpio_*`.
- Dependencies/integration: paired with `driver_gpio.c`, `driver_mipscore.c`, and `embedded.c`; serial init is only compiled with `CONFIG_SSB_SERIAL`.
- Hardware behavior: EXTIF exposes a smaller GPIO block and external UART/flash timing knobs compared with ChipCommon; timing registers are programmed from nanosecond-derived values in MIPS core init.
- Risks: UART probing temporarily `ioremap`s fixed external UART addresses and uses loopback register heuristics; that is inherently hardware-assumptive. GPIO operations are serialized with a local spinlock but not globally across other subsystems touching shared hardware.
- Study notes: EXTIF is the fallback control core when ChipCommon is absent; many SSB helpers branch on `ssb_chipco_available()` vs `ssb_extif_available()`.
