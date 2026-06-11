# Research: sources/bpf-next/drivers/hwspinlock/stm32_hwspinlock.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/stm32_hwspinlock.c`
STM32 backend for 32 mutex-style hardware locks, with runtime PM and an `hsem` clock. Core logic is write-then-read ownership testing in `stm32_hwspinlock_trylock()`, `STM32_MUTEX_COREID` tagging, probe-time lock-array setup, and runtime suspend/resume that gates the clock. Dependencies are MMIO, clocks, runtime PM, OF, and the generic core. Main study point is lifecycle handling: probe explicitly seeds runtime-PM state before registering the bank, and cleanup is split between devm actions and PM callbacks.
