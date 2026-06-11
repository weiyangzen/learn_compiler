# Research: sources/bpf-next/arch/mips/ath79/setup.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/ath79/setup.c`
Purpose: main ath79 machine setup: SoC detection, memory setup, DT handoff, clock/time init, halt handler, IRQ init. Important symbols: `ath79_detect_sys_type()`, `plat_mem_setup()`, `plat_time_init()`, global `ath79_soc`/`ath79_soc_rev`, formatted `ath79_sys_type`. Dependencies: reset/PLL MMIO mapping, OF clock APIs, firmware FDT/env access, memory-region detection. Integration: central bootstrap file wiring early arch services. Risks/study notes: SoC detection is register-decoding-heavy with panic on unknown IDs; some variants alias to shared SoC enums (`QCN550X` -> `QCA956X`); setup order matters because later helpers assume mapped reset/PLL bases.
