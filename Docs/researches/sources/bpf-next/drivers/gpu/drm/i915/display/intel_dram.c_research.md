# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dram.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dram.c`
Detects DRAM topology/type/frequency across many Intel generations using uncore, IOSF sideband, PCODE, and MCHBAR registers. Important paths are legacy `intel_mem_freq()`/`intel_fsb_freq()`, Skylake/ICL channel DIMM parsing, Broxton DIMM decoding, and modern `xelpdp_get_dram_info()`; `intel_dram_detect()` allocates `display->dram.info` and dispatches by display generation. Risks are heavy dependence on undocumented/encoded register fields, many `MISSING_CASE()` fallbacks, and deliberately non-fatal probe failures; study the generation split carefully because field meanings change between SKL, ICL, Gen12, and Xe_LPD.
