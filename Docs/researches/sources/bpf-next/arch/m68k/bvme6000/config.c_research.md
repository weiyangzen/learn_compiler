# Research: sources/bpf-next/arch/m68k/bvme6000/config.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/bvme6000/config.c`
Board bring-up for BVME4000/6000: bootinfo parsing, model string, reset path, IRQ/timer setup, clocksource, and raw RTC read/write. Key symbols are `config_bvme6000()`, `bvme6000_sched_init()`, `bvme6000_read_clk()`, `bvme6000_hwclk()`, and machine hooks like `mach_sched_init`/`mach_reset`; it depends on BVME PIT/RTC register layouts from `bvme6000hw.h`, VME boot tags, IRQ APIs, and m68k vector support. Integration role is early machine registration plus timer/clocksource installation and abort-button IRQ handling; risks are heavy reliance on polling/MMIO timing, infinite-loop watchdog reset, fragile clock rollover heuristics, and duplicated RTC access logic also present in `rtc.c`.
