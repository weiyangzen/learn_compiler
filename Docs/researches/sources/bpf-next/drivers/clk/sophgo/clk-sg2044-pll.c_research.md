# Research: sources/bpf-next/drivers/clk/sophgo/clk-sg2044-pll.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2044-pll.c`
Purpose: SG2044 PLL controller driver using `regmap`/syscon rather than raw per-device MMIO.

Important symbols/configuration: `struct sg2044_pll`, `struct sg2044_pll_internal`, and `sg2044_pll_limit`; `sg2044_compute_pll_setting()` searches REFDIV/FBDIV/postdiv values subject to VCO/output limits; `sg2044_pll_set_rate()` updates VCO range select, calibration bits, and update-enable bits before re-enabling the PLL; many PLL instances are declared read-only (`FPLL*`, `DPLL*`) while `MPLL*` are writable.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2044-pll.h`, `regmap`, and the parent device’s syscon node via `device_node_to_regmap()`; registers clocks through a `platform_device_id` table, not OF match data.

Risks: `sg2044_pll_update_vcosel()` return value is ignored by `sg2044_pll_set_rate()`; ID-to-slot sizing assumes IDs are compact within `desc->num_pll`; writable/reconfigurable behavior is split across two register halves, so partial write failure could leave mismatched state.

Study notes: unlike SG2042, the PLL provider is not a standalone MMIO island; it is layered on a parent syscon/regmap and offsets into a shared block.
