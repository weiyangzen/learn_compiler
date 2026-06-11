## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

This chunk is a partial register-offset map for AMD DCN 3.1.4 display hardware. It contains only `#define` constants: MMIO register addresses plus matching `*_BASE_IDX` values, grouped by `// addressBlock:` comments that identify hardware sub-blocks and their base-address domains. There is no executable logic here; its role is to provide the numeric register namespace that lower-level DRM/AMDGPU code uses to program display IP blocks.

Important visible symbol families:
- Legacy DP/DIG pipeline blocks for instance 3/4: `regDP3_*`, `regDIG4_*`, `regDP4_*`, plus companion packet/audio blocks `regVPG4_*`, `regAFMT4_*`, `regDME4_*`.
- DCIO and GPIO/control plumbing: `regDCIO_*`, `regDC_GPIO_*`, `regUNIPHY*_*`, `regPWRSEQ0_*`, `regPWRSEQ1_*`.
- DSC and perfmon blocks: `regDSC_TOP0..3_*`, `regDSCCIF0..3_*`, `regDSCC0..3_*`, `regDC_PERFMON17..21_*`.
- Display writeback / color pipeline: `regDWB_*`, `regFC_*`, `regDCHVM_*`.
- HPO DP path blocks for newer high-performance output: `regDP_STREAM_ENC0..2_*`, `regAPG0..2_*`, `regVPG5..7_*`, `regDP_SYM32_ENC0..2_*`, `regDP_LINK_ENC0..1_*`, `regDP_DPHY_SYM320/321_*`.

Dependencies and integration role:
- This header depends structurally on companion register-field headers elsewhere in the ASIC register tree; offsets alone are not enough to program hardware without masks/shifts.
- Driver code that performs register reads/writes will include this file to resolve block-relative names to fixed addresses.
- The `addressBlock` comments are important integration metadata: they show which IP block each offset belongs to, and repeated families across instances expose the driver’s multi-pipe replication model.
- `*_BASE_IDX` is uniformly `2` in the visible chunk, so consumers likely combine the offset with a shared register-base table rather than hardcoding per-block BAR math in each callsite.

Risks:
- This file is effectively hardware ABI data. Any wrong offset, wrong instance number, or wrong ASIC-version pairing would misprogram the display engine.
- The many repeated blocks are easy to misuse when porting code between instances (`DP3` vs `DP4`, `DSCC0` vs `DSCC1`, `ENC0` vs `ENC1/2`).
- Large runs of `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` and similar reserved registers expose opaque hardware space; touching them from code without documentation would be high risk.
- This chunk is truncated mid-definition at `regDP_SYM32_ENC2_*`, so it is not a complete view of the file.

Study notes:
- Naming pattern is consistent: `reg<instance>_<register>` for offsets, same name plus `_BASE_IDX` for the register-base selector.
- The visible block layout shows both older DIG/DP transmit blocks and newer HPO DP encoder/symbol-encoder blocks coexisting in the same ASIC map.
- For understanding behavior, the most useful next files would be the matching mask/shift headers and the DCN 3.1.4 source files that reference these macros; this header alone tells you address topology, not field semantics.
