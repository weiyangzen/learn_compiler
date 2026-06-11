# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun4i-a10.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun4i-a10.c`
Shared pinctrl driver for A10, A20, and R40-class SoCs, using one superset table plus variant masks to express SoC-specific mux differences.

Important symbols/configuration: variant bits `PINCTRL_SUN4I_A10`, `PINCTRL_SUN7I_A20`, `PINCTRL_SUN8I_R40`; `sun4i_a10_pins[]` uses `SUNXI_FUNCTION_VARIANT(...)` heavily; descriptor enables `.irq_banks = 1`, `.irq_read_needs_mux = true`, `.disable_strict_mode = true`; probe passes the matched variant bitmask as flags to `sunxi_pinctrl_init_with_flags`.

Dependencies/integration: relies on `of_device_get_match_data()` to select the active SoC variant from one driver instance; built-in platform driver matches three compatibles.

Risks: variant gating is subtle and ABI-sensitive for existing DTs; comments note deliberate preservation of legacy names (`i2s` vs `i2s0`) and undocumented SPDIF functions, so cleanup could break old trees; `disable_strict_mode` suggests the hardware or binding model tolerates overlapping/permissive assignments.

Study notes: this file is the best example of the older sunxi strategy of one superset driver serving closely related SoCs; comments document where the table encodes hardware quirks rather than pure manual transcription.
