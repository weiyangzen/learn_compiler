## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h` (partial chunk)

**Purpose**
This chunk is a register bitfield definition header for AMD DCN 1.0 display hardware. It exposes `__SHIFT` and `*_MASK` macros for programming MMIO registers in several display pipeline blocks, mainly color-management (`CM`), display pipe processor top/control (`DPP_TOP`), format conversion/cursor (`CNVC_CFG`/`CNVC_CUR`), scaler (`DSCL`), and performance monitor (`DC_PERFMON`).

**Important symbols/configuration**
- Color-management families for pipe instances:
  - `CM1_*` and `CM2_*` cover degamma (`CM_*_DGAM_*`), regamma (`CM_*_RGAM_*`), HDR multiplier, range clamp, denorm, output dithering/random seeds, and memory power control.
  - Large repeated tables like `*_RAMA_REGION_*` / `*_RAMB_REGION_*` define piecewise-linear LUT layout: LUT offsets, segment counts, start/end/base/slope fields for B/G/R channels.
- Performance monitor blocks:
  - `DC_PERFMON13_*` and `DC_PERFMON14_*` define event selection, count mode, interrupt/ack bits, counter state, high/low value readback, and run-enable routing.
- DPP/DPP-top control:
  - `DPP_TOP2_*` and `DPP_TOP3_*` expose clock gating, soft reset, CRC capture, and host-read pacing.
- Conversion/cursor blocks:
  - `CNVC_CFG2_*` / `CNVC_CFG3_*` define surface pixel format, expansion/bypass/floating-point output, denorm controls, and color keying.
  - `CNVC_CUR2_*` / `CNVC_CUR3_*` define cursor enable/mode, min/max, colors, and FP scale/bias.
- Scaler blocks:
  - `DSCL2_*` and `DSCL3_*` define coefficient RAM programming, tap counts, scale ratios/init values, overscan/recout geometry, line-buffer format/memory partitioning, memory power, and output buffer control.

**Dependencies**
- This header is pure macro data; it has no visible code-level dependencies in the chunk.
- It is intended for low-level driver code that composes register values via bit shifts/masks and writes them to hardware registers.
- It likely relies on matching register-address definitions elsewhere; this chunk only provides field encodings, not addresses.

**Integration role**
- Serves as the ABI-like contract between display driver logic and hardware register layout.
- The repeated per-instance naming (`CM1` vs `CM2`, `DPP_TOP2` vs `DPP_TOP3`, `DSCL2` vs `DSCL3`) suggests the same programming model is replicated across display pipes.
- The LUT-region macros are especially central for color pipeline programming because they define packed register layouts for piecewise gamma/degamma tables.

**Risks**
- High copy/paste or generator-skew risk: many blocks are near-identical except instance numbers and prefixes.
- Bitfield misuse is easy: some fields pack two values into one register, and several masks are narrow/non-byte-aligned.
- Hardware-facing headers are fragile under silent spec drift; a wrong mask or shift would program incorrect colors, scaler behavior, or perf counters.
- The chunk ends mid-definition (`DSCL3_SCL_BLACK_OFFSET__SCL_BLACK_OFFS`), so this is an incomplete view.

**Study notes**
- Treat this as mostly auto-generated register metadata rather than hand-written logic.
- The fastest way to navigate is by block prefix:
  - `CM*` for color pipeline
  - `DC_PERFMON*` for counters/interrupts
  - `DPP_TOP*` for pipe control/CRC/reset
  - `CNVC_*` for format conversion and cursor
  - `DSCL*` for scaling/filtering/buffer control
- The most semantically rich part of this chunk is the LUT programming layout (`RAMA`/`RAMB`, region offsets/segments, start/end/slope/base), which likely underpins gamma curve upload code elsewhere.
