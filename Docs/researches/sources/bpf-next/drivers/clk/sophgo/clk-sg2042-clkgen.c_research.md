# Research: sources/bpf-next/drivers/clk/sophgo/clk-sg2042-clkgen.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2042-clkgen.c`
Purpose: SG2042 clock-generator driver covering dividers, muxes, and gates downstream of separate PLL providers.

Important symbols/configuration: custom `sg2042_divider_clock`, `sg2042_gate_clock`, `sg2042_mux_clock`; clock hierarchy is split into level-1 gates/dividers, muxes, then level-2 dividers/gates; divider writes use a reset-assert/update/deassert sequence; muxes use `sg2042_mux_table = {1, 0}` to map parent index to hardware encoding; notifier `sg2042_mux_notifier_cb()` temporarily switches mutable muxes to `fpll` during rate changes.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2042-clkgen.h`, common storage in `clk-sg2042.h`, and parent clock names exported by the SG2042 PLL driver; publishes a onecell provider via `platform_driver`.

Risks: allocation size uses the count of declared clocks rather than an explicit max ID, so it assumes clock IDs are dense and zero-based; several comments document knowingly inaccurate modeled rates due to hidden fixed 1/2 dividers; notifier hardcodes parent index `1` as `fpll`; some clocks are intentionally read-only because hardware width is insufficient.

Study notes: registration order matters because arrays like `clk_gate_ddr01_div0` are backfilled with registered parent `clk_hw` pointers. The comments around mux encoding are worth reading closely.
