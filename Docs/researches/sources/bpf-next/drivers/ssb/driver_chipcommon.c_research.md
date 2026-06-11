# Research: sources/bpf-next/drivers/ssb/driver_chipcommon.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_chipcommon.c`
- Purpose: driver for the SSB ChipCommon core, covering clock mode control, timing setup, watchdog, GPIO register access, and optional UART discovery.
- Important symbols: `ssb_chipcommon_init/suspend/resume`, `ssb_chipco_set_clockmode`, watchdog helpers, GPIO accessors (`ssb_chipco_gpio_*`), `ssb_chipco_serial_init`, and internal clock/power helpers like `chipco_powercontrol_init`.
- Dependencies/integration: relies on bus/chip metadata (`chip_id`, `chip_rev`, `bustype`), PMU helpers from `driver_chipcommon_pmu.c`, PCI XTAL control, and MIPS IRQ helpers for UART/watchdog paths.
- Hardware/config behavior: heavily revision- and capability-dependent (`SSB_CHIPCO_CAP_PMU`, `CAP_PCTL`, various PLL types). Some behavior only applies to embedded SoC buses.
- Risks: many magic timings and register layouts are chip/revision specific; unsupported newer revisions are often short-circuited rather than generalized. GPIO and clock APIs are exported and form a de facto internal subsystem ABI for other SSB files.
- Study notes: the initialization order matters: PMU init -> power control init -> fast clock mode -> delay calculation -> watchdog timing. This file is a central hub for embedded SSB behavior.
