# Research: sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-ccu.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-ccu.c`
- Purpose: branch-clock driver for LPC18xx/LPC43xx CCU, exposing gate and optional read-only div-by-2 state per branch register.
- Important symbols: `clk_branches[]`, `lpc18xx_ccu_branch_clk_get()`, custom gate ops enforcing the documented disable sequence, `lpc18xx_ccu_register_branch_gate_div()`.
- Dependencies: DT clock offsets from `dt-bindings/clock/lpc18xx-ccu.h`, composite clock registration, OF provider with custom phandle lookup.
- Integration role: consumes base-clock names from DT `clock-names`, registers all matching downstream branch clocks, and resolves consumer requests by branch register offset.
- Risks: branch lookup depends on exact `clock-names` strings matching `base_name` in `clk_branches[]`; missing or mismatched names silently omit entire subtrees. Gate `.is_enabled()` refuses register access if parent/base clock is off to avoid hangs, which is correct but means status can read “disabled” when parent is simply unavailable.
- Study notes: bus branches become the parent for following siblings within the same base group, modeling hierarchical CCU layout.
