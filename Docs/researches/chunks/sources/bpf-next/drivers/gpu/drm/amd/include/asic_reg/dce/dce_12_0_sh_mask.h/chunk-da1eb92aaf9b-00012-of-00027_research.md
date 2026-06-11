## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

Partial view of an auto-generated AMD DCE 12.0 register bitfield header. This chunk is entirely `#define` data: per-register `__SHIFT` and `__MASK` constants used to pack/unpack MMIO register fields in the display pipeline. There is no executable logic here; its purpose is to provide ABI-stable hardware layout metadata for driver code elsewhere.

Important visible symbol families:
- `DCP5_*`: display controller pipe fields for graphics surface flips, compression, prescale, CSC, gamut remap, degamma/regamma, LUT access, cursor control, CRC capture, DVMM/PTE settings, GSL sync, XDMA underflow/timeout, and surface counters.
- `LB5_*`: line buffer and keyer timing/configuration, interrupt status, urgency/buffer state, AFR/MVP flip controls.
- `DCFE5_*`: front-end clock gating, soft reset, memory power control/status, flush, misc low-power toggles.
- `DC_PERFMON8_*`: perf counter selection, counter state, monitor control, interrupt reporting, high/low counter reads.
- `DMIF_PG5_*`: display memory interface arbitration, watermark masking, urgency/stutter/self-refresh/P-state controls, DVMM flip status.
- `SCL5_*`: scaler coefficient RAM programming, tap/filter control, scale ratios/init values, viewport/overscan, update/conflict status.
- `BLND5_*`: blender global alpha/mode/stereo config, underflow/update/v-update locks, pending-register status.
- `CRTC5_*`: timing generator registers for totals/blanks/syncs, triggers, stereo, interrupts, CRC windows/data, DRR/range timing, external sync, static-screen detection.
- `FMT5_*`: output formatter clamp/expansion, pixel encoding/subsampling, truncation and dithering controls. The chunk ends mid-definition in `FMT5_FMT_BIT_DEPTH_CONTROL`, so this section is incomplete in the prompt.

Dependencies and integration role:
- Meant to be consumed with matching register-address headers and common bitfield helper macros/functions in the AMD DRM stack.
- Prefixes encode hardware subblocks and instances (`DCP5`, `CRTC5`, `SCL5`, etc.), so callers must pair the right mask header with the correct IP block/register offset table.
- Comments like `// addressBlock: dce_dc_crtc5_dispdec` show the hardware block boundaries that higher-level modesetting, flip, power, perfmon, and color-management code depend on.

Risks:
- High risk of silent misuse if a caller mixes `SHIFT` from one field/block with a `MASK` from another, or uses the wrong block instance.
- Many fields are update/lock/pending/ack bits; ordering bugs in surrounding driver code can cause missed flips, stale double-buffered state, or spurious interrupts.
- Power-management and DVMM fields are hardware-sensitive; incorrect values can break stutter/self-refresh, P-state transitions, or memory fetch behavior.
- This file carries little semantic guidance beyond names; valid enum values/ranges are not encoded here.
- The prompt begins mid-line and ends mid-macro, so this chunk should be treated as partial coverage only.

Study notes:
- Read these macros as register-schema data, not hand-written logic.
- The naming pattern is consistent: `BLOCK_REGISTER__FIELD__SHIFT` and `...__MASK`; that makes it straightforward to trace bit packing in call sites.
- For understanding driver behavior, focus on clusters: flip/update (`*_UPDATE`, `*_FLIP_*`), color pipeline (`CSC`, `DEGAMMA`, `REGAMMA`, `LUT`, `FMT`), timing/interrupts (`CRTC*`, `LB*`), and memory/power (`DMIF*`, `DCFE*`, `DVMM*`).
- Because this is hardware-interface code, correctness depends on exact bit positions; even trivial-looking edits would be ABI-breaking for the driver/hardware contract.
