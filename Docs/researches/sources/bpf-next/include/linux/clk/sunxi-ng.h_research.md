# Research: sources/bpf-next/include/linux/clk/sunxi-ng.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/clk/sunxi-ng.h`
- Purpose: Allwinner sunxi-ng clock helper declarations.
- Important symbols/configuration: `sunxi_ccu_set_mmc_timing_mode()`, `sunxi_ccu_get_mmc_timing_mode()`, and `sun6i_rtc_ccu_probe()`.
- Dependencies: uses `struct clk`, `struct device`, and MMIO.
- Integration role: exposes a small control surface for MMC timing-mode selection and RTC CCU probing outside the immediate driver implementation.
- Risks: timing-mode APIs take raw `struct clk *`, so misuse depends on caller knowing the clock is MMC-capable.
- Study notes: this is targeted integration glue around the broader sunxi CCU implementation.
