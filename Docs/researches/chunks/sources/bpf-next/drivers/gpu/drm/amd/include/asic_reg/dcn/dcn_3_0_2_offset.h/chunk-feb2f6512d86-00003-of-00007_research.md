## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

Partial generated register-offset header for AMD DCN 3.0.2 display hardware. This chunk is almost entirely `#define` pairs mapping register names to MMIO offsets plus a fixed `*_BASE_IDX 2`, with `// addressBlock` and `// base address` comments grouping registers by hardware block. It is ABI-facing metadata rather than executable logic: driver code will use these constants to address display pipeline registers.

Important visible symbol families:
- `mmCNVC_CFG{2,3,4}_*`: per-DPP conversion/config registers for pixel format, FP bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, degamma/realpha.
- `mmCNVC_CUR{2,3,4}_*`: cursor control/color/scale-bias registers.
- `mmDSCL{2,3,4}_*`: scaler setup, tap RAM programming, scale ratios/init, overscan, recout/MPC sizing, line buffer, memory power.
- `mmCM{2,3,4}_*`: color-management pipeline, including post-CSC, gamut remap, gamma correction (`GAMCOR_*`), blend gamma (`BLNDGAM_*`), shaper LUTs, 3D LUTs, HDR multiplier, memory power, debug access.
- `mmDC_PERFMON{13,14,15,16}_*`: performance counter/monitor control and sampled values.
- `mmFMT{0..4}_*`, `mmDPG{0..4}_*`, `mmOPPBUF{0..4}_*`, `mmOPP_PIPE{0..4}_*`, `mmOPP_PIPE_CRC{0..4}_*`: output pixel processor formatting, test-pattern generation, OPP buffering, pipe control, CRC capture.
- `mmDSCRM{0..4}_*`: DSC forwarding configuration.
- `mmODM{0..4}_*`: OPTC input mux/data-format/clock/width/memory config.
- Chunk ends at the start of `mmOTG0_*`, so OTG coverage is incomplete here.

Dependencies and integration role:
- Depends on companion register field headers (masks/shifts) and low-level MMIO access helpers elsewhere in the AMD DRM stack; this file alone provides only addresses.
- Naming shows tight coupling to display pipeline instances: DPP2-4, OPP0-4, ODM0-4, perfmon blocks 13-16. Driver code likely selects one instance and indexes into these register families when programming a pipe.
- `addressBlock` and `base address` comments are useful for correlating logical sub-blocks with hardware layout, but the actual programmable contract here is the macro name to offset mapping.

Risks:
- This is mechanically generated data, so correctness risk is mostly bad generation or stale silicon mappings; a single wrong offset would silently target the wrong register.
- High repetition across instances makes manual edits hazardous.
- `*_BASE_IDX` is uniform in this chunk, so consumers must understand what that index means from other code; it is not explained here.
- The chunk begins mid-token (`ne mmCNVC...`) and ends mid-definition (`mmOTG0_OTG_H_TOTAL_BASE_IDX`), so it is not a complete standalone view.

Study notes:
- Read by block, not linearly: `CNVC -> DSCL -> CM -> PERFMON` forms a DPP/display-pipe programming sequence, while `FMT/DPG/OPP/DSCRM/ODM/OTG` belongs to output formatting/timing.
- The long `CM*` regions are the densest part of this chunk and likely matter most for HDR, gamut, gamma, and LUT programming.
- Instance numbering is informative: this slice mainly covers later display pipelines (`2/3/4`) plus all visible OPP instances (`0..4`).
