# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi3660.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3660.c`
Purpose: extensive Hi3660 multi-block clock driver covering CRGCTRL, PMUCTRL, PCTRL, SCTRL, and IOMCU domains, using a mix of early DT init, later platform probing, and shared helper registration.

Important symbols/configuration: fixed-rate array `hi3660_fixed_rate_clks`; large CRGCTRL gate/mux/divider/fixed-factor tables; PMU/PCTRL/SCTRL/IOMCU-specific tables; staged init functions `hi3660_clk_crgctrl_early_init()`, `hi3660_clk_crgctrl_init()`, `hi3660_clk_pctrl_init()`, `hi3660_clk_pmuctrl_init()`, `hi3660_clk_sctrl_init()`, `hi3660_clk_iomcu_init()`; persistent `clk_crgctrl_data`; `CLK_OF_DECLARE_DRIVER` for early CRGCTRL registration and a platform driver for later block init.

Dependencies: HiSilicon clock helper library, OF match dispatch, common clock framework, multiple register blocks described by different compatibles.

Integration role: centralizes several related controller blocks while ensuring core CRGCTRL fixed-rate clocks exist early enough for dependent registrations. The later platform probe selects an init routine per compatible.

Risks: split early/late init with shared global `clk_crgctrl_data` is subtle and ordering-sensitive; unresolved clocks are prefilled with `-EPROBE_DEFER`, then validated later. Large hand-written tables and mux parent arrays are error-prone, and only post-registration error logging exists for many failures.

Study notes: this file is primarily data-driven despite its size. The notable architectural detail is the two-phase CRGCTRL setup: early fixed-rate publication, then full tree completion once the driver probes.
