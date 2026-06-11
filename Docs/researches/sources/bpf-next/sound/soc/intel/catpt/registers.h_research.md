# Research: sources/bpf-next/sound/soc/intel/catpt/registers.h

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/registers.h`
Register map and MMIO helper layer for CATPT SHIM, PCI, DMA, SSP, and DRAM address translation. It defines all clock/power/IPC bit masks, default reset values, host<->DSP DRAM offset conversions, SRAM sizing macros, and `readl`/`writel`/poll wrappers that every low-level file uses; study the `catpt_*_addr()` and `catpt_*_poll_*()` macros first, and note the usual macro risks: multiple evaluations are mostly avoided but side effects remain possible if callers are careless.
