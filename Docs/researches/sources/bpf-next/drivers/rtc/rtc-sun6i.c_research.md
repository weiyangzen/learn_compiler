# Research: sources/bpf-next/drivers/rtc/rtc-sun6i.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sun6i.c`
- Purpose/integration: Allwinner A31/A23/H3/H6/etc. RTC driver plus early clock-provider initialization for LOSC/internal oscillator/gated outputs; also exposes GP battery-backed data as NVMEM.
- Key symbols/deps: `sun6i_rtc_clk_init()` registers clocks via `CLK_OF_DECLARE_DRIVER`, `sun6i_rtc_gettime()/settime()` support either YMD+HMS or newer linear-day encoding, `sun6i_rtc_setalarm()` uses either absolute wall-clock alarm registers or relative counter semantics depending on SoC flag; depends on clock framework, optional RTC CCU, OF, IRQ, NVMEM, PM.
- Risks/study notes: global static `sun6i_rtc` couples clock-init and later platform-driver probe, which is unusual; alarm semantics and `range_max` differ materially for `RTC_LINEAR_DAY` SoCs, so compatibility data is central.
