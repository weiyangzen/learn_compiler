# Research: sources/bpf-next/drivers/perf/fsl_imx9_ddr_perf.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/fsl_imx9_ddr_perf.c`
Implements the newer i.MX9 DDRC PerfMon block with one dedicated 64-bit cycle counter and ten 32-bit event counters. Important pieces are encoded event IDs that may embed a required counter (`ID(counter,id)`), two AXI filter programming models (`DDR_PERF_AXI_FILTER_V1/V2`), per-SoC DT match data, and global/local counter control helpers around `PMGC0`, `PMLCA`, and `PMC`. Dependencies are DT/platform MMIO, perf, IRQs, and CPU hotplug. Integration role is a fairly standard platform PMU: probe allocates an ID, sets IRQ affinity, registers cpu-hotplug migration, then registers perf and exposes `identifier`, `cpumask`, `events`, and `format`. Risks/study notes: filter event `73` is overloaded and remapped differently on i.MX93 vs i.MX95; counters are cleared on every update, so reads are snapshot-like rather than cumulative hardware reads; event allocation mixes dedicated counters and auto-assigned reference counters.
