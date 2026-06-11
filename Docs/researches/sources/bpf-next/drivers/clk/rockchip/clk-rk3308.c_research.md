# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3308.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3308.c`
Purpose: RK3308 CRU driver focused on audio-heavy topology. It defines PLLs, CPU transitions, bus/peri/audio/storage/network clocks, extensive I2S/SPDIF/PDM fractional trees, and the main CRU provider.

Important symbols/configuration:
- `rk3308_pll_rates[]`, `rk3308_cpuclk_rates[]`, and `rk3308_cpuclk_data` define core operating points; armclk can select from `apll/vpll0/vpll1`.
- The `PNAME(...)` set is especially large because the SoC has many audio endpoints: multiple 8-channel and 2-channel I2S blocks, SPDIF TX/RX, PDM, RTC32K sources, Wi-Fi, MAC, and mixed PLL/xin/usb parents.
- `rk3308_pll_clks[]` registers `apll/dpll/vpll0/vpll1`.
- `rk3308_clk_branches[]` is organized by diagrams and heavily uses `COMPOSITE_FRACMUX` for audio and UART clocks.
- `rk3308_critical_clocks[]` keeps bus/peri/audio backbone and DDR clocks alive.

Dependencies:
- CCF + Rockchip `"clk.h"`.
- `dt-bindings/clock/rk3308-cru.h`.
- DT compatible `"rockchip,rk3308-cru"`.

Integration role:
- `rk3308_clk_init()` follows the standard Rockchip flow: map CRU, size clock IDs, create provider, register PLLs and branches, protect critical clocks, register armclk/soft reset/restart notifier, publish provider.
- The driver exposes RK3308 as a clock-centric audio SoC: most interesting integration paths are fractional audio clocks rather than display/GPU complexity.

Risks:
- The audio tree is deep and repetitive; wrong parent names or mux bitfields can quietly break only one TX/RX direction or one channel-width variant.
- Several RX/TX “div” and “div50” definitions share very similar register patterns; review against the TRM/helper semantics before assuming they are distinct.
- Some mux parent arrays include `"dummy"` placeholders or external master-clock inputs; those are a sign that not all parent slots are functional in the same way.
- `mux_core_mask = 0x3` for armclk is wider than many earlier SoCs, so CPU parent-switch handling is more complex.

Study notes:
- This file is the clearest audio-clock case in the set; the repeated `src -> frac -> mux -> final gate/out` pattern is worth tracing once for I2S and once for SPDIF.
- RTC32K generation is also more involved than older SoCs: frac source plus divider source plus mux to the final `clk_rtc32k`.
- Compared with PX30, RK3308 shifts complexity away from display/video and toward synchronized audio-rate generation.
