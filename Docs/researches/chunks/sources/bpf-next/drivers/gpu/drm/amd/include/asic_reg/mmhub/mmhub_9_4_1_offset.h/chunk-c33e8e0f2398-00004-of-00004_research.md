## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is the tail of an AMD GPU MMHUB 9.4.1 register-offset header. It defines preprocessor constants mapping named MMHUB/UTCL2 virtual-memory registers to MMIO register offsets, plus matching `_BASE_IDX` constants. The visible section is entirely declarative: no functions, structs, or executable logic.

Important symbols are grouped by generated `addressBlock` comments. The visible groups cover `mmhub_utcl2_vmsharedpfdec:1`, `vmsharedvcdec:1`, `vmsharedhvdec:1`, ATC L2 perf counter blocks, and VM L2 perf counter blocks. Most registers have `BASE_IDX 1`, indicating they belong to the second base-index/register aperture instance. The register names expose VM aperture setup, framebuffer location, AGP/system aperture limits, HBM/cacheable DRAM ranges, XGMI/GPUIOV controls, IOMMU/ATS controls, per-VF framebuffer size offsets, MARC base/relocation/length registers, and performance counter configuration/result registers.

The chunk starts in the middle of a repeated VML2VC1 VM context table range: context 10-15 page-table start addresses, then context 0-15 page-table end addresses, each split into `LO32`/`HI32` offsets. The first visible line appears truncated or missing its leading `#define`/macro prefix due to chunk boundaries, so this chunk alone should not be treated as syntactically complete.

Dependencies are implicit C preprocessor consumers in the AMD DRM driver stack. These macros are likely included by generated register access code or hardware programming paths that use symbolic offsets with lower-level MMIO read/write helpers. No local includes are visible in this chunk.

Integration role: this file is ABI/binary-tooling-relevant in the hardware sense because the numeric offsets define the contract between driver code and ASIC registers. Any offset change can redirect MMIO accesses to the wrong register. The regular naming pattern also matters for generated tables, diagnostics, and scripts that may derive register families from macro names.

Risks and study notes: treat the constants as generated hardware data, not hand-authored business logic. The main risks are off-by-one offsets in repeated context/VF/perfcounter sequences, stale values relative to silicon documentation, and accidental edits breaking register programming. When studying usage, search for macro names without `_BASE_IDX` first, then trace how the paired base index is combined with MMIO base-address tables.
