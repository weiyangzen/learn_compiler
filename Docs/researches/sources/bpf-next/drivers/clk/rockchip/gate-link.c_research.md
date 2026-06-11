# Research: sources/bpf-next/drivers/clk/rockchip/gate-link.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/gate-link.c`
Purpose: runtime-PM-aware registration path for “linked gate” Rockchip clocks that must keep another clock prepared through PM clock management.

- Important symbols: `rk_clk_gate_link_register()` registers the gate itself; `rk_clk_gate_link_probe()` enables runtime PM, creates a `pm_clk` domain, looks up the linked clock by ID, adds it to PM tracking, and then registers the gate; `rk_clk_gate_link_pm_ops` delegates suspend/resume to `pm_clk_*`.
- Dependencies: `pm_runtime`, `pm_clock`, Rockchip provider lookup helpers, and the platform device created by `rockchip_clk_register_late_branches()`.
- Integration role: this implements `branch_linked_gate`, which is intentionally excluded from the normal immediate registration path in `clk.c`.
- Risks: `rockchip_clk_get_lookup()` return value is passed to `pm_clk_add_clk()` without local validation, so late-registration ordering or bad IDs would surface here. Cleanup only removes the linked PM clock on the registration failure path.
- Study notes: this is a small adapter layer; the real design point is that some gates need runtime PM semantics instead of plain `clk_register_gate()`.
