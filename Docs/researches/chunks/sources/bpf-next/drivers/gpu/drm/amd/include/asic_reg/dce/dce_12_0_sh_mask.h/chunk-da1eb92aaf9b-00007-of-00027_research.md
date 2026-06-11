## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a pure register-field metadata header for AMD DCE 12.0 display hardware. It defines `#define` pairs of `__SHIFT` and `__MASK` constants, grouped by `addressBlock` comments, so driver code can pack/unpack MMIO register bitfields without hardcoding literals. There is no executable logic here; its value is as an ABI-like contract between display driver code and the hardware register layout.

Important visible symbol groups:
- `LB0_*`: line buffer status, urgency, AFR/MVP flip control, swap-lock control.
- `DCFE0_*`: front-end clock gating, soft reset, memory power control/status, flush, misc ECO control.
- `DC_PERFMON3_*`: perf counter selection, run/stop policy, interrupt state, count value high/low access.
- `DMIF_PG0_*`: pipe arbitration, watermark masks, urgency/stutter/low-power controls, DVMM forced-flip status.
- `SCL0_*`: scaler coefficient RAM access, tap/filter setup, scale ratios/init, viewport/overscan, update/conflict state.
- `BLND0_*`: blender mode, stereo/superAA options, underflow interrupt, v-update locking.
- `CRTC0_*`: the largest block here, covering timing totals/syncs, trigger inputs, stereo, snapshots, update locks, test pattern generation, interrupts, CRC windows/data, external timing sync, static-screen detection, 3D/GSL/DRR control.
- `FMT0_*`: output formatter clamp, subsampling/pixel encoding, truncation/dithering, CRC, stereo side-by-side, 4:2:0 timing.
- `DCP1_*`: graphics plane/cursor/color-pipeline controls including surface addresses, flips, DFQ, prescale, CSC, gamut remap, LUT/regamma programming, CRC, DVMM PTE tuning, GSL, cursor, and XDMA recovery/underflow detection.

Dependencies and integration role:
- This header is data-only and depends on includers that know the register addresses and perform MMIO reads/writes; those address definitions are not visible in this chunk.
- Naming shows strong coupling to DCE pipeline stages: display front end (`DCFE`), scaler (`SCL`), blender (`BLND`), timing controller (`CRTC`), formatter (`FMT`), display controller pipe (`DCP`), DMIF, and perfmon.
- Instance suffixes matter: `0` and `1` indicate per-pipe/per-block register namespaces, so callers must match the correct hardware instance.

Risks:
- Wrong `SHIFT`/`MASK` pairing or wrong block instance will silently program the wrong bits.
- Many fields are update-locked or double-buffered (`*_UPDATE`, `*_UPDATE_LOCK`, `*_DOUBLE_BUFFER_CONTROL`); writes likely need vblank-safe sequencing in calling code.
- Memory-address and PTE fields (`*_SURFACE_ADDRESS*`, `DVMM_*`) are hardware-facing and width/alignment sensitive.
- Power/clock/reset fields (`DCFE0_DCFE_CLOCK_CONTROL`, `DCFE0_DCFE_SOFT_RESET`, `*_MEM_PWR_*`) are high-impact: accidental misuse can stall a display pipe.
- The chunk ends mid-definition (`DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS__G`), so this is not a complete view of the file.

Study notes:
- Treat each register as a packed schema: field name + `SHIFT` + `MASK`.
- `addressBlock:` comments are the best structural map for navigating the header.
- Repeated patterns across blocks (`*_CONTROL`, `*_STATUS`, `*_UPDATE`, `*_INTERRUPT_*`, `*_CRC_*`) reveal standard DCE programming idioms.
- For follow-up study, trace one pipeline path in order: `DCP1 -> SCL0 -> BLND0 -> CRTC0 -> FMT0`, then correlate with front-end/memory blocks `DCFE0`, `DMIF_PG0`, and `LB0`.
