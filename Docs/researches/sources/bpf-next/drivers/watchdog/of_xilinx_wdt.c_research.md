# Research: sources/bpf-next/drivers/watchdog/of_xilinx_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/of_xilinx_wdt.c`
Xilinx timebase watchdog driver for OF platforms, with a fixed hardware-configured timeout derived from `xlnx,wdt-interval` and either a common-clock source or `clock-frequency`. Important parts are the two enable bits split across `TWCSR0/1`, `xwdt_selftest()` checking that the timebase register advances, and `xlnx,wdt-enable-once` being mapped to `nowayout`. Risk is that timeout is not runtime-adjustable despite watchdog-core registration; configuration is effectively DT- and hardware-defined.
