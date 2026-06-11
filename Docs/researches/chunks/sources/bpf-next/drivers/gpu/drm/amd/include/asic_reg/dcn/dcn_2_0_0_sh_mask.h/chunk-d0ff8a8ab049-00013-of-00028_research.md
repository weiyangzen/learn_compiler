## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h` (partial chunk)

This chunk is a generated hardware-definition header for AMD DCN 2.0 display blocks. It contains only preprocessor constants, mostly paired `__SHIFT` and `__MASK` macros, which describe bitfield layout for MMIO registers. There is no executable logic here; the file is part of the driver’s hardware ABI surface.

**Important symbols and layout**
- Naming pattern is consistent: `BLOCK_INSTANCE_REGISTER__FIELD__SHIFT` and `...__MASK`.
- Visible register families:
  - `FMT5_*`: formatter/output formatting controls such as dynamic expansion, pixel encoding, subsampling, truncation, dithering seeds, clamp control, stereo, and 4:2:0/4:2:2 behavior.
  - `DPG5_*`: display pattern generator controls for mode, bit depth, resolution, ramp, colors, and double-buffer status.
  - `OPPBUF5_*`, `OPP_PIPE5_*`, `OPP_PIPE_CRC5_*`, `OPP_TOP_*`: output pixel processor buffering, pipe gating/bypass, CRC capture, and top-level clock control.
  - `DSCRM0_*` through `DSCRM5_*`: DSC forward-routing enable/source/pending/status bits.
  - `DC_PERFMON18_*`: performance counter selection, counter state, interrupt, high/low value, and run-control fields.
  - `ODM0_*` through `ODM5_*`: OPTC input mux/segmentation, data format, DSC bytes-per-pixel, width, clock, memory config.
  - `OTG0_*`, `OTG1_*`, and start of `OTG2_*`: output timing generator timing, sync, interrupts, CRC windows/results, stereo, GSL, DRR, update locks, startup/update timing, pipe update status.
- Repetition across numbered instances shows the same register model replicated per display pipe.

**Dependencies and integration role**
- These macros depend on companion address/register-offset headers and register access helpers elsewhere in the AMD display stack; this chunk only provides field geometry, not register addresses or accessors.
- Integration role is low-level and central: driver code uses these masks/shifts for read-modify-write programming of display pipeline hardware.
- The visible blocks span most of the display output path: formatter -> pattern/output pipe -> compression forwarding -> output data merger -> timing generator.

**Risks**
- Any incorrect mask/shift silently misprograms hardware; failures would likely appear as display corruption, bad timing, CRC mismatches, broken DSC routing, or missed interrupts.
- The file is highly repetitive and likely generated, so manual edits are high risk and typo-prone.
- Many registers expose `DOUBLE_BUFFER_PENDING`, update-lock, or status bits; callers must respect programming sequencing rather than writing fields arbitrarily.
- This chunk is partial and ends mid-`OTG2_*`, so analysis should not assume full OTG2 coverage.

**Study notes**
- Treat this as a hardware contract, not business logic.
- When reading call sites, map prefixes to pipeline stages:
  - `FMT` for color/depth formatting
  - `DPG` for test pattern generation
  - `OPP` for output pixel processing/CRC
  - `DSCRM` for DSC forwarding
  - `ODM` for segment/input muxing
  - `OTG` for scanout timing and interrupts
- For debugging, the status/pending/interrupt fields in `OTG*`, `DC_PERFMON18_*`, and `OPP_PIPE_CRC5_*` are the highest-signal symbols in this chunk.
- There are no structs, enums, functions, tests, or scripts in the visible portion; the value here is entirely in stable bitfield definitions.
