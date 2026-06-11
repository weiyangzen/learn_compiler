# Research: sources/bpf-next/drivers/clk/davinci/pll.h

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/davinci/pll.h`
Purpose: shared declarations and macros for the DaVinci PLL subsystem.

Important symbols/configuration: PLL feature flags (`PLL_HAS_CLKMODE`, `PLL_HAS_PREDIV`, `PLL_PLLM_2X`, etc.), SYSCLK flags (`SYSCLK_ARM_RATE`, `SYSCLK_ALWAYS_ENABLED`, `SYSCLK_FIXED_DIV`), data structs `davinci_pll_clk_info`, `davinci_pll_sysclk_info`, `davinci_pll_obsclk_info`, helper macro `SYSCLK(...)`, and exported registration/init prototypes.

Dependencies: bitops, clk-provider, OF, regmap types.

Integration role: contract between the generic implementation in `pll.c` and SoC descriptor files like `pll-da850.c`.

Risks: flag combinations encode hardware quirks compactly, so incorrect descriptor data would silently produce wrong tree behavior. The `SYSCLK` macro stringifies parent/clock names, tying C identifiers directly to public clock names.

Study notes: reading this header first clarifies how little SoC files need to implement: mostly populate descriptor structs and arrays.
