## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a hardware register bitfield map for AMD DCE 12.0 display blocks. It contains only `#define` constants, mostly paired `__SHIFT` and `__MASK` macros, so its purpose is to let driver code encode/decode MMIO register fields without hardcoding bit positions. The chunk is clearly partial: it starts mid-definition and ends mid-definition, so only visible blocks should be treated as authoritative here.

Important visible symbol groups:
- `CRTCV0_*` and `CRTCV1_*`: timing-generator/CRTC fields for sync, vblank/vsync, stereo, CRC windows, interrupts, GSL/ext timing sync, test pattern generation, update locking, and frame/line counters.
- `UNP1_*`: graphics surface programming for the display fetch/unpacker path: format/depth/tiling, swap/crossbar, primary/secondary surface addresses, pitch, offsets, flips, DVMM PTE behavior, CRC, stereo flip, and rotation.
- `LBV1_*`: line buffer formatting, memory sizing, vline/vblank interrupts, keying, urgency, and buffer fullness/emptiness status.
- `SCLV1_*`: scaler coefficient RAM access, tap counts, scale ratios, filter init values, viewport/overscan, and update state.
- `COL_MAN1_*`: color-management pipeline controls for input/output CSC, prescale, regamma/input gamma/degamma/gamut remap, clamp ranges, and FIFO error reporting.
- `DCFEV1_*`: front-end clock/reset/memory-power/flush controls, showing block-level power-gating and reset orchestration.
- `DC_PERFMON12_*`: display performance monitor/counter programming and interrupt status.
- `DMIFV_PG1_*`: pipe arbitration, urgency, stutter, and NB P-state watermark controls for DMIF/DPG paths.
- `BLNDV1_*`: blending, stereo-mux behavior, update lock, and underflow interrupt controls.

Dependencies and integration role:
- This header depends on consumer code elsewhere to combine these masks/shifts with register addresses and MMIO read/write helpers; no addresses or helper macros are defined in the visible chunk.
- The `// addressBlock:` comments show how the file is partitioned by hardware sub-block (`dispdec` display-decode/frontend pipeline pieces). That makes the header a low-level contract between ASIC documentation/generation tooling and the DRM display driver.
- Because fields cover fetch, scaling, color, blending, timing, interrupts, power, and perfmon, this file is part of the ABI-like hardware programming surface: if a mask is wrong, higher-level modeset/flip/color code can silently misprogram hardware.

Risks:
- This looks generated; generation errors or stale specs would propagate broadly.
- Many fields differ only by suffix (`_L`/`_C`, `A`/`B`, `V0`/`V1`, `WINDOWA`/`WINDOWB`), so copy/paste misuse in consumers is a real risk.
- Address-bearing fields such as `UNP1_UNP_GRPH_*SURFACE_ADDRESS*` split low/high parts; consumers must assemble/disassemble correctly and respect alignment implied by `__SHIFT 0x8`.
- Update/lock/pending bits (`*_UPDATE`, `*_DOUBLE_BUFFER_CONTROL`, `*_MASTER_UPDATE_LOCK`) indicate sequencing hazards: programming order matters, and writes may not take effect immediately.
- Interrupt/status registers often pair `OCCURRED`, `STATUS`, `CLEAR`, and `INT_TYPE`; wrong ack/clear semantics can lose events.
- The chunk boundary itself is risky for research: the leading `RTC_EXT_TIMING_SYNC_INT_STATUS__SHIFT` token and trailing truncated `...FRAME_COUNT_MASK` line show missing context.

Study notes:
- Read these macros as field metadata, not behavior. Behavior must come from the consumer code that writes the registers.
- The naming convention is consistent: register name between the first and second `__`, field name after that, with separate `__SHIFT` and `__MASK`.
- For reverse-mapping driver behavior, start from block families in pipeline order visible here: `UNP1` fetch -> `LBV1` line buffer -> `SCLV1` scaler -> `COL_MAN1` color -> `BLNDV1` blend -> `CRTCV1` timing/output, with `DCFEV1`/`DMIFV_PG1` providing frontend/power/arbitration control.
- Since no enums are visible, symbolic values for many mode fields (`*_MODE`, `*_FORMAT`, `*_SELECT`) must exist elsewhere.
