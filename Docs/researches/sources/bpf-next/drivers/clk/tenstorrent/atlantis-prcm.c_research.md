# Research: sources/bpf-next/drivers/clk/tenstorrent/atlantis-prcm.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/tenstorrent/atlantis-prcm.c`
- Full Tenstorrent Atlantis PRCM clock driver: defines custom CCF clock types for muxes, gates, shared gates, dividers, fixed factors, and PLLs; instantiates a static RCPU/NOC clock tree; probes via regmap and registers a onecell provider plus an auxiliary reset device.
- Important pieces are the per-clock structs around `struct atlantis_clk_common`, the clock ops (`atlantis_clk_*_ops`), the macro-based static clock declarations (`ATLANTIS_PLL_DEFINE`, `ATLANTIS_MUX_DEFINE`, etc.), shared gate refcount handling with `refcount_lock`, and the `atlantis_rcpu_clks[]` / `atlantis_prcm_rcpu_data` tables that map dt-binding IDs to `clk_hw`.
- Dependencies are dt-bindings for Atlantis RCPU clocks, regmap MMIO, auxiliary bus, and the common clock framework; visible risks are that divider clocks are read-only/recalc-only despite carrying `flags`, shared-gate software refcounts are not synchronized to boot-time hardware state, and the OF match table only exposes `"tenstorrent,atlantis-prcm-rcpu"` even though the Kconfig/help text mentions additional domains.
