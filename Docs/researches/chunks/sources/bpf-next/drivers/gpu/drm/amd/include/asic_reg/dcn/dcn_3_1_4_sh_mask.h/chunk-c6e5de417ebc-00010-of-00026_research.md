## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

Partial view of a generated-style AMD DCN 3.1.4 register bitfield header. This chunk defines C preprocessor `#define` constants for register field shifts and masks. It starts mid-register definition and ends mid-definition, so the visible content should be treated as one slice of a much larger hardware register map.

Important symbol groups visible:

- `CM0_*` and `CM1_*`: color management fields for gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, 3D LUTs, CSC/gamut-remap matrices, bias/scale/offset values, de-alpha/re-alpha controls, and memory power controls/status.
- Repeated `RAMA` / `RAMB` region definitions encode LUT region pairs such as `REGION_0_1` through `REGION_32_33`, each with `*_LUT_OFFSET` and `*_NUM_SEGMENTS` fields.
- `DC_PERFMON10_*`: performance monitor counter control, state, interrupt/status, high/low value readout, and run-enable configuration fields.
- `DPP_TOP1_*`: DPP block clock gating, soft reset, CRC values/control, and host read rate control.
- `CNVC_CFG1_*`: converter pixel format, format control, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix, degamma, and realpha fields.
- `CNVC_CUR1_*`: cursor control/color/floating-point scale-bias fields.
- `DSCL1_*`: scaler coefficient RAM, scaler mode/taps, filter ratios/init values, overscan, blanking, recout/MPC size, line-buffer format/memory power, output buffer control, and memory power fields.

The file’s core convention is a paired macro scheme:

- `REGISTER__FIELD__SHIFT` gives the bit offset.
- `REGISTER__FIELD_MASK` gives the already-positioned mask.

Examples include `CM1_CM_GAMCOR_CONTROL__CM_GAMCOR_MODE__SHIFT` with `CM1_CM_GAMCOR_CONTROL__CM_GAMCOR_MODE_MASK`, and `DSCL1_SCL_MODE__DSCL_MODE__SHIFT` with `DSCL1_SCL_MODE__DSCL_MODE_MASK`.

Dependencies are implicit: this chunk has no visible includes, functions, structs, or enums. Its consumers must know the AMD register-access convention and combine masks/shifts correctly when reading or writing MMIO register fields. The constants use `L`-suffixed hexadecimal literals, including full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0xFFFF0000L`.

Integration role: this is hardware-interface source, not algorithmic logic. It provides the ABI-relevant bit layout for DCN display pipeline blocks. Any register programming code using these macros depends on their exact numeric values matching the ASIC register specification.

Risks and study notes:

- Treat edits as high risk: a one-bit error can misprogram display hardware.
- The repeated `RAMA`/`RAMB` blocks are easy to mechanically diff but hard to manually audit; verify patterns by register group and region number.
- Many masks describe packed two-field registers, commonly low 16 bits plus high 16 bits, or paired LUT region fields at shifts `0x0`, `0xc`, `0x10`, and `0x1c`.
- Several fields expose status/current-state bits, such as `*_MODE_CURRENT`, `*_UPDATE_PENDING`, and memory power state fields; these are likely read-sensitive compared with pure configuration fields.
- Because this is a partial chunk, do not assume header guards, include order, generation metadata, or complete register coverage from the visible text alone.
