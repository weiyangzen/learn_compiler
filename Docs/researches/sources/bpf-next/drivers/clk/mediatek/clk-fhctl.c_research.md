# Research: sources/bpf-next/drivers/clk/mediatek/clk-fhctl.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-fhctl.c`
Frequency-hopping/SSC control implementation for PLL FHCTL blocks, with variant-specific register layouts (`fhctl_offset_v1/v2`), exported ops via `fhctl_get_ops()`, and hardware init in `fhctl_hw_init()`. The core logic is `fhctl_set_ssc_regs()` plus `hopping_hw_flow()`/`fhctl_hopping()`, which manipulate PLL DDS/postdiv registers under a spinlock and poll monitor registers; main risks are timeout-prone hardware sequences, post-divider updates partly outside the lock, and strong coupling to undocumented bitfield metadata in `struct fh_pll_data`.
