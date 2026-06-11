## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6.0 register shift/mask header. It contains only preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by DRM AMD display code when programming memory-mapped display hardware registers. The view is partial: it starts mid-definition near `DC_GPIO_GENLK_MASK` and ends mid-definition in `DSCC1_DSCC_PPS_CONFIG22`.

Important register groups visible:

- `DC_GPIO_*`: GPIO field definitions for genlock, swaplock, HPD pins, generic GPIO drive strength, pull-up, RX enable, AUX/I2C pad control, PHY AUX selection, and AUX/I2C power-good status.
- `DCIO_UNIPHY{1..4}_UNIPHY_MACRO_CNTL_RESERVED{0..57}`: repeated full-width reserved register fields, each mapping `UNIPHY_MACRO_CNTL_RESERVED` to shift `0x0` and mask `0xFFFFFFFFL`.
- `PWRSEQ{0,1}_*`: panel power sequencing and backlight PWM controls, including GPIO enable/control/mask fields, panel state/delay/reference divider registers, PWM period/control, and grouped register locking.
- `DSCC0_*` and `DSCC1_*`: Display Stream Compression controller fields, including DSC PPS configuration registers, slice/picture dimensions, rate-control parameters, buffer thresholds, range QP/BPG settings, interrupt/status bits, memory power control, debug/error counters, and rate-buffer fullness levels.
- `DSCCIF0_*`: DSC input interface configuration for underflow recovery/status, pixel format, bits per component, picture width/height, and double-buffer update pending.
- `DSC_TOP0_*`: top-level DSC clock/debug controls.
- `DC_PERFMON19_*`: display performance counter control, state, interrupt/status, counter high/low value, and run/stop gating fields.

Dependencies are implicit: this header provides constants consumed by C driver code and register-access helper macros elsewhere. It has no functions, types, includes, or runtime logic in this chunk. The naming convention encodes register, field, and whether the value is a bit shift or mask, enabling call sites to compose read-modify-write operations without hard-coded literals.

Integration role: this is hardware ABI-facing source. Correctness depends on exact match with the DCN 3.6.0 register specification. It is likely paired with address headers and used by AMDGPU display initialization, GPIO/HPD handling, panel power sequencing, DSC programming, and perf monitoring code.

Risks:

- Any incorrect shift or mask can silently program the wrong hardware bit, causing display bring-up failures, broken HPD detection, invalid AUX/I2C behavior, panel power sequencing issues, DSC corruption, or interrupt/status handling bugs.
- Several fields are multi-bit and packed tightly, especially DSC PPS/rate-control registers and AUX/HPD control registers; callers must shift values before masking or use established helper macros.
- Some masks span high bits, including `0x80000000L` and `0xFFFFFFFFL`; signedness assumptions around `L` constants can matter in C expressions if not handled through unsigned register types.
- Repeated reserved UNIPHY definitions expose full 32-bit masks but do not document semantics; driver code should avoid writing reserved fields unless hardware programming sequences explicitly require it.
- Because this is a partial generated header view, do not assume nearby address definitions, include guards, or complete DSCC1 fields from this chunk alone.

Study notes:

- `PWRSEQ0_*` and `PWRSEQ1_*` are structurally mirrored, suggesting two panel power sequence instances with identical bit layouts.
- `DSCC0_*` and `DSCC1_*` are also mirrored for DSC instances; visible PPS registers follow DSC parameter-packing patterns such as width/height pairs, QP ranges, BPG offsets, and RC thresholds.
- HPD and AUX fields are grouped by physical lanes/pads 1 through 6, matching display connector-related hardware blocks.
- `_A`, `_Y`, `_EN`, `_MASK`, `RXEN`, `PULLUPEN`, and drive-strength groups represent common GPIO concepts: output value, read value, output enable, masking/pad configuration, receiver enable, pull-up enable, and electrical tuning.
