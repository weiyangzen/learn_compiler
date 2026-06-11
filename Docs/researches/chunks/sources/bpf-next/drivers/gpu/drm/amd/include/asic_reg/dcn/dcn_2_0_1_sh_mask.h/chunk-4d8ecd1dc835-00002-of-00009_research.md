## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`

Partial view of an auto-generated ASIC register-field header for AMD DCN 2.0.1 display hardware. The file provides `__SHIFT` and `__MASK` macros for MMIO register bitfields; in this chunk it spans HUBP/HUBPREQ/HUBPRET/CURSOR instances `2` and `3`, plus `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and a large portion of `CM0`. This is not executable logic: it is the bitfield vocabulary the DRM AMD display code uses to pack/unpack register values.

Important symbols and configuration patterns:
- Every field appears as paired macros like `FOO__BAR__SHIFT` and `FOO__BAR_MASK`; callers are expected to combine these with register read/write helpers.
- `addressBlock:` comments segment hardware sub-blocks and instances, e.g. `dcbubp2_*`, `dcbubp3_*`, `dpp0_*`; this is the main structure visible in the chunk.
- HUBP/HUBPREQ/HUBPRET sections cover surface addresses, pitches, flip control, in-use tracking, TTU/QoS watermarks, blanking/prefetch timing, memory power control/status, and read-line/vblank interrupts. Representative registers include `HUBP2_DCHUBP_CNTL`, `HUBPREQ2_DCSURF_FLIP_CONTROL`, `HUBPREQ3_DCN_GLOBAL_TTU_CNTL`, and `HUBPRET3_HUBPRET_INTERRUPT`.
- Cursor sections (`CURSOR0_2_*`, `CURSOR0_3_*`) define enable/mode/pitch, stereo offsets, secure/system/snoop bits, DMDATA sideband controls, and cursor memory power states.
- `DPP_TOP0_*` exposes DPP clock gating, soft reset, CRC capture, and host-read throttling.
- `CNVC_CFG0_*` and `CNVC_CUR0_*` define pixel-format conversion, expansion/clamp/bypass flags, color-keying, alpha LUTs, and cursor color/floating-point scale-bias controls.
- `DSCL0_*` covers scaler coefficient RAM access, tap counts, scale ratios/init phases, recout sizes, line-buffer partitioning, overscan, and memory power control.
- `CM0_*` is a large color-management map: CSC matrices, gamut remap matrices, biases, DGAM/BLNDGAM LUT control, and extensive piecewise-region programming registers.

Dependencies and integration role:
- This header depends on surrounding AMD register-definition infrastructure: matching register-offset headers and common bitfield helper macros/functions elsewhere in the driver. By itself it only names bit positions and masks.
- It is effectively hardware-interface metadata. Any display pipeline code that programs DCN HUBP/DPP/DSCL/CM blocks will consume these constants to assemble register values, so the header sits on an ABI-like boundary between kernel driver code and ASIC register layout.
- The repeated instance-specific blocks (`2`, `3`, `0`) suggest code generation from a hardware database, enabling per-pipe/per-block programming without hand-written bit positions.

Risks visible from the chunk:
- Because this file is pure constants, a single bad mask or shift silently corrupts hardware programming; there is no local type safety or semantic validation.
- The high repetition across instances makes generator or copy-forward mistakes particularly dangerous; if one instance diverges incorrectly, runtime symptoms would look like per-pipe display bugs.
- Some names/comments look mechanically generated and slightly noisy, e.g. `SURFACE_INUSE_RAED_NO_LATCH` and `//HUBPREQ2_DCSURF_FLIP_CONTROL.,`; these are not proof of functional bugs, but they are clues that consumers should trust the generator pipeline more than surface polish.
- Address fields are split into low/high halves across many registers, so call sites must combine them correctly and respect security/system/snoop/TMZ companion bits.

Study notes:
- Read this file as a schema, not as behavior. The useful unit is the register family: surface setup, flip sequencing, TTU/QoS, cursor fetch, scaler, color conversion, color management.
- The HUBP2/HUBP3 and HUBPREQ2/HUBPREQ3 blocks are nearly mirrored; comparing them is a fast way to understand per-instance naming conventions.
- For later research, pair these masks with the corresponding register-address header and the driver code that writes `HUBP*`, `DSCL*`, and `CM*` registers; that is where the actual sequencing and policy live.
