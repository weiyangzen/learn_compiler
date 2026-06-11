## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is the tail of a generated DCN 3.0 register-offset header. Its purpose is to bind symbolic register names to fixed MMIO or indexed-register offsets, grouped by hardware `addressBlock` comments and paired with `*_BASE_IDX` selectors that indicate the register aperture/context.

Important visible symbol groups:
- `mmMPC_RMU0/1/2_*`: large repeated tables for MPC RMU shaper and 3D LUT programming. Visible controls cover shaper offsets/scales, LUT index/data/write masks, piecewise region programming (`RAMA_REGION_*`, `RAMB_REGION_*`), and 3DLUT output normalization/offsets.
- `mmDC_PERFMON28_*`, `mmDC_PERFMON29_*`: display performance monitor counter/control/state registers.
- `mmAFMT6_*`, `mmVPG6_*`, `mmDME6_*`: audio formatter, video packet generator, and DME control blocks for pipe/instance `6`.
- `mmHPO_TOP_CLOCK_CONTROL`: top-level HPO clock control register.
- `mmABM0_*` through `mmABM5_*`: repeated adaptive backlight management blocks with PWM controls, ACE thresholds/slopes, histogram/luma statistics, sample rates, and histogram result bins.
- `mmCORB_*`, `mmRIRB_*`, `mmIMMEDIATE_*`, `mmDMA_POSITION_*`: HDA/Azalia controller registers.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: classic VGA indexed register IDs.
- `ixAZALIA_*`, `ixAZF0STREAM*_*`, `ixAZF0ENDPOINT*_*`, `ixAZF0INPUTENDPOINT*_*`: Azalia codec, stream, endpoint, and input-endpoint indexed register maps.

Dependencies and structure:
- This header is data-only: no functions, types, or logic, just `#define`s plus `addressBlock`/`base address` comments.
- It depends on external register-access code knowing how to combine the numeric offset with the appropriate base aperture and whether the symbol is `mm*` MMIO-style or `ix*` indexed-register style.
- Repetition across instances is systematic: RMU0/1/2, ABM0-5, stream0-15, endpoint0-7, inputendpoint0-7. That suggests callers are expected to select instance-specific macros rather than compute offsets ad hoc.

Integration role:
- This file is an ABI-adjacent hardware contract. Driver code can use these constants to target exact DCN/HDA/VGA hardware registers without embedding raw numbers.
- The `*_BASE_IDX` values are part of that contract; most display/MMIO blocks here use `3`, while Azalia/VGA indexed blocks use `0` or `1`. Correct block/context selection is as important as the offset itself.

Risks in this chunk:
- Many registers intentionally alias the same offset under different semantic names, e.g. `mmCORB_WRITE_POINTER` and `mmCORB_READ_POINTER` both at `0x0000`, and several control/status/size triplets sharing offsets. Misunderstanding the access path or subfield layout would cause incorrect programming.
- The instance-heavy repetition makes copy/paste or wrong-instance bugs easy; `ABM0`..`ABM5` and endpoint/stream families are visually similar but distinct.
- This is only an offset header: no bitfields, access widths, reset values, or sequencing rules are present here. Safe use requires companion mask/shift definitions or programming documentation not visible in this chunk.
- Because it is likely generated, manual edits would be fragile unless the generation source is updated.

Study notes:
- Read by block, not linearly: `MPC/RMU`, `PERFMON`, `AFMT/VPG/DME`, `ABM`, `HDA/Azalia`, `VGA`.
- Naming convention is informative: `CONTROL`, `STATUS`, `INDEX`, `DATA`, `READ_WRITE_CONTROL`, `OUT_OFFSET_*`, `HG_RESULT_*`, `AUDIO_DESCRIPTOR*`, `SINK_INFO*`.
- For reverse engineering or driver study, the ABM and Azalia sections are the richest in functional surface area; the RMU/3DLUT section is the main display color-processing block visible here.
