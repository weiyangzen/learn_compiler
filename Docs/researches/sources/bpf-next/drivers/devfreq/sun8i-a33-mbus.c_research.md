# Research: sources/bpf-next/drivers/devfreq/sun8i-a33-mbus.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/sun8i-a33-mbus.c`
- Allwinner MBUS/DRAM devfreq driver: constructs a dynamic OPP table from allowable DRAM dividers, monitors peak MBUS bandwidth via PMU counters, and performs hardware MDFS transitions directly when `simple_ondemand` changes DDR rate.
- Important symbols: `sun8i_a33_mbus_set_dram_freq()` updates refresh timing, ODT state, self-refresh/VTF settings, triggers MDFS, and restarts PMU counters; `sun8i_a33_mbus_get_dram_status()` reports peak bandwidth against a computed nominal bandwidth; variant data constrains divider range and ODT threshold.
- Integration/risk notes: the driver locks both DRAM and MBUS clock rates exclusively to keep measurement math valid; OPPs are dynamic and removed on exit; suspend/resume only manage the bus clock, while device removal restores the initial DRAM frequency explicitly.
