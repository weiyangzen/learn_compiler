# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-rtc.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-rtc.h`
- Purpose: local ID definitions for RTC CCU clocks layered on top of DT binding IDs.
- Important symbols/configuration: defines only local additions/offsets such as `CLK_IOSC_32K`, `CLK_EXT_OSC32K_GATE`, `CLK_OSC24M_32K`, `CLK_RTC_32K`; `CLK_NUMBER` ends at `CLK_RTC_32K + 1`.
- Dependencies: includes `dt-bindings/clock/sun6i-rtc.h`.
- Integration role: indexes the `sun6i_rtc_ccu_hw_clks.hws[]` table.
- Risks: compact numbering means any mismatch with binding-defined earlier IDs breaks provider consumers.
- Study notes: the small header reflects that some IDs come directly from the binding include rather than being redeclared locally.
