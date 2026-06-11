# Research: sources/bpf-next/drivers/gpu/drm/amd/include/navi10_ip_offset.h

Source group: `group-001575-94d7a1a39f9d`
Grouped report: `Docs/researches/groups/group-001575-94d7a1a39f9d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_ip_offset.h`
- Purpose: generated ASIC-specific register-base map for Navi10 IP blocks. It exposes both typed tables (`struct IP_BASE_INSTANCE`, `struct IP_BASE`) and a fully flattened macro namespace like `GC_BASE__INST0_SEG1`.
- Important symbols/configuration: `MAX_INSTANCE` is `6` and `MAX_SEGMENT` is `6`, so consumers can index up to six instances with six segment slots each. Most blocks only populate `instance[0]`; multi-segment blocks include `CLK_BASE`, `DCN_BASE`, `GC_BASE`, `NBIO_BASE`, `SMUIO_BASE`, and `VCN_BASE`.
- Dependencies: relies on basic C integer types and the kernel attribute `__maybe_unused`; otherwise it is standalone data. The macro duplication suggests it is consumed by preprocessor-heavy register headers and by C code that prefers array indexing.
- Integration role: this is part of the AMDGPU hardware-description layer. Driver code for register access, block bring-up, or per-IP register offset calculation can use either the structured constants or the per-instance/per-segment macros to derive MMIO addresses.
- Risks: nearly all entries beyond populated segments are literal zero, so incorrect instance/segment selection can silently map to address `0`. The file is also highly redundant; if generated data and macros ever diverge, bugs would be hard to spot in review.
- Study notes: notable Navi10 layout points visible here are shared `MP0_BASE`/`MP1_BASE` starting at `0x00016000`, `NBIO_BASE` carrying four nonzero segments, and `RSMU_BASE` existing as its own block. This header models a simpler topology than later SoCs because almost every IP block is single-instance.
