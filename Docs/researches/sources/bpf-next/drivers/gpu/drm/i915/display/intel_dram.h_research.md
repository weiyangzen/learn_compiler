# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dram.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dram.h`
Defines `struct dram_info` and the public DRAM query helpers. The enum includes mainstream and discrete-memory types (`GDDR`, `GDDR_ECC`), and the struct mixes frequency, topology, and bandwidth-affecting booleans such as `ecc_impacting_de_bw`; integration role is as cached platform capability data rather than active control.
