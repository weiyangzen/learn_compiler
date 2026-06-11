# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-rtc.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-rtc.c`
- Purpose: RTC-domain CCU support for newer sun6i-style RTC blocks used on H616, R329, and A523, including internal oscillator handling and 32 kHz fanout selection.
- Important symbols/configuration: `sun6i_rtc_match_data` drives per-SoC behavior; custom `ccu_iosc_ops` and `ccu_iosc_32k_ops` implement calibrated/non-calibrated internal oscillator logic; `osc32k_clk`, `rtc_32k_clk`, and `osc32k_fanout_clk` are muxes whose parent counts are patched at probe time.
- Dependencies: Linux clock/of APIs, sunxi-ng common clock helpers, and `ccu-sun6i-rtc.h`.
- Integration role: `sun6i_rtc_ccu_probe()` is a helper, not a standalone platform driver here; it conditionally links external 32 kHz input, mutates registration data based on the matched compatible, then calls `devm_sunxi_ccu_probe()`.
- Risks: global `have_iosc_calibration` affects clock ops behavior process-wide for this compilation unit; registration data structures are mutated at probe time, so correctness depends on one-time initialization assumptions; missing external oscillator turns `ext-osc32k-gate` into an unregistered orphan.
- Study notes: this file mixes declarative CCU descriptions with real clock-op logic, unlike most SoC CCU files; the calibration path derives rates from raw RTC calibration register contents.
