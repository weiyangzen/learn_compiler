# Research: sources/bpf-next/include/linux/platform_data/clk-fch.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/clk-fch.h`
Small platform-data struct for AMD FCH miscellaneous clocks. `struct fch_clk_data` provides an MMIO base pointer and clock name. There is almost no policy here; correctness depends on the caller binding the right MMIO region to the intended clock instance.
