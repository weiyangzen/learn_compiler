## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a generated register-offset map for AMD DCN 3.0.1 display hardware. It does not contain executable logic; it defines `#define` macros mapping symbolic register names to MMIO offsets, grouped by hardware block via `// addressBlock:` comments and per-instance `*_BASE_IDX` tags.

Purpose and visible structure:
- The file encodes register layouts for display pipeline blocks, especially HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon for instances `2` and `3`, then DPP pipelines `0`, `1`, and the start of `2`.
- Register families are clearly repeated per hardware instance, e.g. `mmHUBPREQ2_*` vs `mmHUBPREQ3_*`, `mmDPP_TOP0_*` / `1` / `2`, `mmCM0_*` / `1` / `2`.
- `addressBlock` comments plus `base address` annotations show the logical register-bank partitioning consumers must respect.

Important symbols/configuration visible here:
- HUBP/HUBPREQ/HUBPRET blocks:
  - `mmHUBP[23]_DCSURF_*`, `mmHUBP[23]_DCHUBP_*`, `mmHUBP[23]_HUBP_CLK_CNTL`, `mmHUBP[23]_HUBPREQ_DEBUG*`.
  - `mmHUBPREQ[23]_*` covers surface pitch, primary/secondary/meta surface addresses, flip control, in-use tracking, VM aperture/TLB control, TTU/QoS tuning, prefetch/vblank/flip timing parameters, cursor settings, and memory power control.
  - `mmHUBPRET[23]_*` exposes read-line and interrupt/status control for the prefetch return path.
- Cursor blocks:
  - `mmCURSOR0_[23]_*` define cursor surface address, size, position, hotspot, stereo control, DMDATA controls, and memory power state.
- Perfmon blocks:
  - `mmDC_PERFMON8_*`, `9_*`, `10_*`, `11_*` define per-block counter/control/status registers.
- DPP blocks:
  - `mmDPP_TOP[0-2]_*` for top-level DPP control/reset/CRC.
  - `mmCNVC_CFG[0-2]_*` and `mmCNVC_CUR[0-2]_*` for format conversion, pre-CSC, keying, alpha, cursor color.
  - `mmDSCL[0-2]_*` for scaler coefficients, ratios, recout, LB/OBUF, and memory power.
  - `mmCM[0-2]_*` for color management: post-CSC, gamut remap, gamma correction, blend gamma, HDR multiplier, shaper LUTs, 3D LUTs, and debug access.
- Nearly every symbol has a paired `*_BASE_IDX` macro, and every visible one is `2` in this chunk. That suggests a uniform register-routing index for this ASIC generation/region.

Dependencies and integration role:
- This header is a low-level ABI-like contract between driver code and hardware programming sequences. Other code will use these offsets to issue register reads/writes; this file alone does not define bitfields or semantics.
- The repeated naming scheme is the main integration affordance: driver code can often template per-pipe/per-block programming by switching instance-numbered macros.
- `base address` comments are documentation only in this chunk, but they are important for validating instance replication and spotting block boundaries.

Risks and caveats:
- This is a partial chunk: it starts mid-define (`N_C_BASE_IDX 2`) and ends mid-symbol (`mmCM2_CM_SHAPER_RAMA_REGION_12_13`), so any completeness assumptions would be unsafe.
- Because the file is macro-only, the main failure mode is using the wrong instance/block offset; errors would silently program the wrong hardware register.
- Large repeated tables are prone to generation or copy mistakes, so neighboring instance alignment is worth diffing when debugging.
- Address comments and macro values must stay synchronized with the matching ASIC revision; these definitions are effectively hardware-version-specific.

Study notes:
- Read this as a hardware map, not as logic. Start from block families (`HUBPREQ`, `DSCL`, `CM`) and compare the instance-numbered replicas.
- The `CM*` regions are especially dense and likely back color pipelines with LUT-heavy programming flows.
- For practical use, pair this header mentally with three missing layers: register field masks/shifts, register access helpers, and higher-level pipe programming code.
