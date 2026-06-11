# Research: sources/bpf-next/drivers/rtc/rtc-mt2712.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mt2712.c`
- Purpose: MediaTek MT2712 RTC driver with protected write sequencing, alarm IRQ, and wakeup support.
- Important symbols: register map `MT2712_*`, `mt2712_rtc_write_trigger()`, `mt2712_rtc_writeif_unlock()`, `powerlost` tracking, `mt2712_rtc_hw_init()`.
- Dependencies/integration: platform MMIO + threaded IRQ, OF match `mediatek,mt2712-rtc`, PM sleep hooks using `enable_irq_wake()`.
- Risks: IRQ handler reads `MT2712_IRQ_STA` but does not visibly acknowledge/clear it; year decode/encode masks after adding/subtracting 100, which appears to wrap years above 2027; `read_time()` returns `-EINVAL` while `powerlost` is set.
- Study notes: init checks `POWERKEY1/2` to detect retained state, then rewrites them and unlocks the write interface; alarm masks day-of-week explicitly via `MT2712_AL_MASK_DOW`.
