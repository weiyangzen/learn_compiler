# Research: sources/bpf-next/drivers/clk/pxa/clk-pxa3xx.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/pxa/clk-pxa3xx.c`
Purpose: legacy non-DT/non-fully-converted PXA3xx clock init and rate logic. It models PLL/core/bus clocks, CKEN-gated peripheral clocks, and the DT fallback hook for `"marvell,pxa300-clocks"`.

Important symbols/configuration:
- Register layout and bitfields: `ACCR`, `ACSR`, `CKENA/B/C`, `AC97_DIV`, plus `ACCR_*` masks/selectors.
- Runtime helpers: `pxa3xx_get_clk_frequency_khz()`, `pxa3xx_clk_update_accr()`, `pxa3xx_is_ring_osc_forced()`.
- Read-only clock implementations:
  - `clk_pxa3xx_ac97_get_rate()`
  - `clk_pxa3xx_smemc_get_rate()`
  - `clk_pxa3xx_system_bus_get_rate()/get_parent()`
  - `clk_pxa3xx_core_get_parent()`
  - `clk_pxa3xx_run_get_rate()`
  - `clk_pxa3xx_cpll_get_rate()`
- Clock description tables: `pxa3xx_clocks`, per-SoC variants `pxa300_310_clocks`, `pxa320_clocks`, `pxa93x_clocks`.
- Base registration: fixed oscillators, fixed factors (`spll_624mhz`, `ring_osc_60mhz`), dummy aliases, and CKEN registration via `clk_pxa_cken_init()`.

Dependencies/integration:
- Uses Linux common clock framework, PXA-specific helpers from `"clk-pxa.h"` / `<linux/clk/pxa.h>`, CPU ID helpers (`cpu_is_pxa*()`), and `pxa3xx_smemc_get_memclkdiv()`.
- Uses ARM coprocessor instructions (`mrc`/`mcr` on `p14`) to read/write `XCLKCFG`, so this is tightly tied to PXA3xx CPU hardware behavior.
- `CLK_OF_DECLARE()` enables very early DT-based registration.

Risks:
- `pxa3xx_get_clk_frequency_khz()` prints fractional MHz using the wrong array entries (`clks[0]` with RO print, `clks[1]` with run print, etc.); diagnostics may be misleading.
- `pxa3xx_clk_update_accr()` busy-waits on `ACSR` convergence with no timeout.
- `clk_pxa3xx_cpll_get_rate()` still contains `pr_info("RJK: ...")`, which looks like leftover debug logging in a hot path.
- Several tables encode hardware assumptions directly (`hss_mult`, `smcfs_mult`, CKEN bit split across `CKENA/B`); wrong silicon match would misclock peripherals.

Study notes:
- The core model is: fixed oscillators -> PLL-derived clocks -> muxed `core`/`system_bus` -> CKEN-gated consumer clocks.
- Ring oscillator fallback (`ACCR_D0CS`) is central: many parent selectors dynamically switch between safe 60 MHz and normal PLL paths.
