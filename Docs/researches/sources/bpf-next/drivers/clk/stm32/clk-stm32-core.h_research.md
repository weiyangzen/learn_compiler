# Research: sources/bpf-next/drivers/clk/stm32/clk-stm32-core.h

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/clk-stm32-core.h`
- Purpose: shared type/macro definitions for the generic STM32 RCC clock framework.
- Important symbols:
  - Hardware metadata structs: `stm32_mux_cfg`, `stm32_gate_cfg`, `stm32_div_cfg`, `stm32_composite_cfg`.
  - Registration descriptor `struct clock_config` ties a binding ID, security ID, concrete clock object, and registration callback together.
  - Runtime shared data `struct clk_stm32_clock_data` holds gate counters, gate/mux/divider tables, and optional `is_multi_mux()` callback.
  - SoC match descriptor `struct stm32_rcc_match_data` carries clock/reset tables plus `check_security`.
  - Runtime clock object types: `clk_stm32_mux`, `clk_stm32_gate`, `clk_stm32_div`, `clk_stm32_composite`.
- Dependencies/configuration: relies on Linux `clk-provider.h`; reset linkage comes through forward-declared `clk_stm32_reset_data`.
- Integration role: SoC drivers populate static instances of these structs and use helper macros `STM32_*_CFG` to build `clock_config` tables in a compact way.
- Risks:
  - `NO_ID` is `0xFFFFFFFF` while subcomponent sentinels are `0xFFFF`; callers must choose the right sentinel width.
  - `sec_id` is an untyped `int`; SoC files overload it for different security schemes.
  - `u32 *table` in `stm32_mux_cfg` is mutable-looking though used as configuration.
- Study notes: this header defines the abstraction boundary: SoC files describe clocks declaratively, core code interprets those tables.
