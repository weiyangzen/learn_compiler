# Research: sources/bpf-next/include/soc/amlogic/meson_ddr_pmu.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/amlogic/meson_ddr_pmu.h`
Declares the hardware abstraction for an Amlogic DDR PMU/bandwidth monitor. Important symbols are channel/counter IDs, `struct dmc_counter`, `struct dmc_hw_info` with ops callbacks, `struct dmc_info`, and create/remove entry points for the platform device.

Dependencies are implicit kernel core types like `u64`, `struct attribute`, and `struct platform_device`. Integration role is a per-SoC backend contract: platform code fills `dmc_hw_info`, while common PMU code uses callbacks to enable monitoring, bind AXI filters, and fetch counters. Risks are mismatch between `MAX_CHANNEL_NUM`, `chann_nr`, and IRQ/counter semantics, plus opaque forward-declared `struct dmc_info` ownership rules. Study note: this is a narrow driver-internal interface, not a user ABI.
