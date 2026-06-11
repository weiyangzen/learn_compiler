## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

Purpose: this chunk is a generated register-offset map for AMD DCN 2.1.0 display hardware. It contains `#define` macros for MMIO register addresses plus companion `*_BASE_IDX` values, grouped by hardware `addressBlock` comments. The visible slice starts mid-block (`CURSOR0_1`) and covers large portions of HUBP/HUBPREQ/HUBPRET/CURSOR/DC_PERFMON blocks for pipe instances 2 and 3, then DPP-side blocks for instances 0 through 3.

Important symbols/configuration:
- `mmHUBP2_*`, `mmHUBP3_*`: HUBP surface/addressing/viewport/request-control registers such as `DCSURF_*`, `DCHUBP_*`, and clock/debug registers.
- `mmHUBPREQ2_*`, `mmHUBPREQ3_*`: request/prefetch/TTU/QoS/VM/flip timing registers; these are the densest sets in the chunk and include primary/secondary surface and metadata address registers, timing watermarks, cursor settings, and VM aperture/TLB control.
- `mmHUBPRET2_*`, `mmHUBPRET3_*`: read-line and memory-power control/status for HUBP return/read buffering.
- `mmCURSOR0_2_*`, `mmCURSOR0_3_*`: cursor plane control, position, hotspot, stereo, DMDATA, and power-state registers.
- `mmDC_PERFMON8_*` through `mmDC_PERFMON13_*`: display performance-monitor counter/control/value registers, attached to HUBP/DPP blocks.
- `mmDPP_TOP[0-3]_*`, `mmCNVC_CFG[0-3]_*`, `mmCNVC_CUR[0-3]_*`, `mmDSCL[0-3]_*`, `mmCM[0-3]_*`: per-pipe display post-processing registers for top control, format conversion, cursor conversion, scaler, and color-management pipeline.
- Nearly every register has `*_BASE_IDX 2`; in this file that looks like a fixed indexing convention used by the register-access layer rather than per-register logic.

Dependencies and integration role:
- This header is data-only: no functions, structs, or logic. It depends on external driver code to consume these macros in register read/write helpers.
- Naming strongly indicates pairing with other ASIC headers that define bitfields/masks for the same registers; this file only supplies offsets.
- The `addressBlock` and `base address` comments are the key integration hints: driver code can map a logical pipeline block to the correct register bank and instance-specific offsets.

Risks:
- No type safety or validation: using the wrong instance macro (`HUBP2` vs `HUBP3`, `DPP0` vs `DPP1`) would silently target the wrong hardware block.
- The file is highly repetitive and appears generated, so manual edits are risky and likely to diverge from upstream generation sources.
- This chunk is partial: it begins in the middle of one cursor block and ends in the middle of `CM3`, so conclusions should stay limited to naming/layout patterns visible here.

Study notes:
- The naming pattern is consistent: `mm<block><instance>_<register>` for offsets, plus `<same>_BASE_IDX`.
- For display-pipe study, read the blocks in pipeline order: `HUBP/HUBPREQ/HUBPRET/CURSOR` for fetch-side work, then `DPP_TOP/CNVC/DSCL/CM` for post-fetch processing.
- Repetition across instances 0-3 is useful for spotting per-pipe equivalence: the register sets are structurally mirrored with only instance numbers and offsets changed.
