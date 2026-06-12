# Chunk Research: chunk_a64b79ab7a8d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`  
Line range: 7372-9907

## Scope And Role

This chunk is a generated-style AMD DCN 3.0.3 ASIC register shift/mask header slice. It contains preprocessor constants only: each hardware register field is exposed as paired `__SHIFT` and `_MASK` macros, grouped by comment headers for address blocks and registers. There are no C functions, structs, enums, or runtime statements in this range.

The range starts at the tail of `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK` and then covers complete or partial register-mask groups for HUBPREQ/HUBPRET/CURSOR/PERFMON blocks for display pipes 0 and 1, followed by DPP0 top, converter, cursor-converter, scaler, and color-management blocks. It ends inside the `CM0_CM_GAMCOR_RAMA_REGION_14_15` macro group; later gamma correction region groups continue after this chunk.

## APIs And Data Shape

The effective API is the macro namespace consumed by AMD display driver code and generated register tables. The visible macros follow these shapes:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field, usually a 32-bit hex literal with `L` suffix.
- Register grouping comments such as `//HUBPREQ0_DCSURF_SURFACE_PITCH`.
- Address-block comments such as `// addressBlock: dce_dc_dcbubp0_dispdec_hubpreq_dispdec`.

This chunk has 2,108 `#define` entries. Major address blocks visible in the requested range are:

- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: `HUBPREQ0_*` surface pitch, VMID, primary/secondary surface and metadata addresses, surface control, flip control and interrupts, in-use tracking, TTU/QoS, VM aperture/TLB, vblank/flip/nominal timing parameters, delivery, cursor settings, and memory power control/status.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: `HUBPRET0_*` control, memory power, read-line control/value/status, and interrupt fields.
- `dce_dc_dcbubp0_dispdec_cursor0_dispdec`: `CURSOR0_0_*` cursor control, address, size, position, hot spot, stereo, memory power, and DMDATA fields.
- `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5_*` counter, perfmon control, counter state, current value, high/low counter fields.
- `dce_dc_dcbubp1_dispdec_hubp_dispdec`: `HUBP1_*` surface config, address/tiling, viewport, request-size, HUBP control, clock control, VMPG, and measurement-window fields.
- `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`, `hubpret`, `cursor0`, and `dcperfmon`: pipe-1 analogues using `HUBPREQ1_*`, `HUBPRET1_*`, `CURSOR0_1_*`, and `DC_PERFMON6_*`.
- `dce_dc_dpp0_dispdec_dpp_top_dispdec`: `DPP_TOP0_*` control, soft reset, CRC, and host-read control fields.
- `dce_dc_dpp0_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG0_*` pixel format, format control, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC, coefficient format, pre-degamma, and pre-realpha fields.
- `dce_dc_dpp0_dispdec_cnvc_cur_dispdec`: `CNVC_CUR0_*` cursor-converter control and color/scale/bias fields.
- `dce_dc_dpp0_dispdec_dscl_dispdec`: `DSCL0_*` scaler coefficient RAM, scale mode/taps, filter ratios/init values, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory, memory power, and output-buffer fields.
- `dce_dc_dpp0_dispdec_cm_dispdec`: `CM0_*` color-management control, post-CSC, gamut remap, bias, gamma correction LUT/control, RAMA/RAMB-like gamma correction start/end/offset and region fields. The chunk reaches through region pair `14_15` only.

## Control Flow

There is no executable control flow in this chunk. Driver control flow is indirect: C code includes this header, selects register fields by macro name, and composes register values using shifts and masks. The semantic ordering is still important because consumers and generators rely on stable macro names and address-block grouping matching the companion register-address header and the generated register list structures.

The repeated pipe pattern is visible: pipe 0 uses `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, and `DC_PERFMON5`; pipe 1 uses `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON6`; DPP resources then begin at `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and `CM0`.

## State And Invariants

The state represented here is hardware register field layout, not mutable software state. Important invariants:

- Each field normally has exactly one shift macro and one mask macro. Multi-field registers appear as contiguous sets of shifts followed by matching masks.
- Masks must correspond to the documented shift and field width; for example paired low/high address macros split 32-bit low address fields from 16-bit high address fields, while VMID fields are 4-bit masks.
- Register names encode hardware block and instance. Changing `0`, `1`, `5`, `6`, or DPP/CM/CNVC/DSCL prefixes changes the hardware target and is not a cosmetic rename.
- Primary/secondary, chroma `_C`, metadata, in-use, and earliest-in-use register families must stay aligned across address low/high and VMID fields.
- Power-control/status fields use related but distinct control/status names; control bits such as `*_SDIS`, `*_LS`, `*_DS`, and `*_SHUTDOWN` should not be conflated with status bits.
- The chunk boundary is not semantic: line 7372 continues a macro group from the preceding chunk, and line 9907 stops before `CM0_CM_GAMCOR_RAMA_REGION_14_15` masks are complete and before later gamma-region register groups.

## Dependencies

Direct dependencies are preprocessor inclusion and generated register-access conventions in the AMDGPU display driver. This header is expected to be used together with companion DCN 3.0.3 ASIC register headers in the same directory, especially address headers that define register offsets for the `_sh_mask.h` field masks.

Visible dependent domains include:

- HUBP/HUBPREQ/HUBPRET plane fetch programming: surface addresses, pitches, tiling/request sizing, viewport dimensions, flip timing, TTU/QoS, VM/TLB behavior, cursor fetch, and memory power.
- Cursor and DMDATA handling for both pipe instances.
- DC performance-monitor counter setup and sampling through `DC_PERFMON5_*` and `DC_PERFMON6_*`.
- DPP top-level control, reset, CRC, and host-read behavior.
- Converter/color pipeline programming: pixel format, alpha/color-key handling, pre-CSC, post-CSC, gamut remap, gamma correction LUTs, and scaler/line-buffer setup.

External to this chunk, code usually consumes these macros through AMD display helper macros and register tables that combine an address macro, a shift macro, and a mask macro for read-modify-write operations.

## Risks And Edge Cases

- This file is generated or generator-compatible hardware data. Manual edits risk silent hardware misprogramming even when the C compiler accepts the header.
- A wrong mask/shift pair can corrupt neighboring fields in the same register, especially packed control registers such as flip control, interrupts, perfmon state/control, DPP CRC control, scaler mode, and color-management controls.
- Instance-number mistakes are high risk. Pipe 0 and pipe 1 groups are nearly identical, but `DC_PERFMON5` vs `DC_PERFMON6`, `CURSOR0_0` vs `CURSOR0_1`, and `HUBPREQ0` vs `HUBPREQ1` are distinct hardware instances.
- Address and metadata fields are split across low/high and primary/secondary/chroma variants. Dropping a `_HIGH`, `_C`, or metadata suffix changes the programmed address or plane.
- Some fields are status/readback bits while others are write controls or clear bits. The macro names alone expose the distinction, but this chunk does not include access policy, volatility, or write-one-to-clear semantics.
- The line range begins and ends mid-register-family. Any report that validates completeness must merge with neighboring chunks before judging missing macros.

## Unresolved Cross-Chunk References

- Lines before 7372 contain the start of the `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK` macro group and earlier `HUBP0_*` definitions. This chunk only sees the final `HUBP_PERFMON_STOP_SEL_DPPCLK_MASK` line from that group.
- Lines after 9907 continue `CM0_CM_GAMCOR_RAMA_REGION_14_15` and later gamma correction region pairs such as `16_17`, `18_19`, and beyond.
- The companion address-offset macros for these shift/mask definitions are outside this chunk and likely live in adjacent generated ASIC register headers.
- Driver call sites that use these macros are outside the requested source slice; resolving exact behavioral use requires searching AMD display modules for `HUBPREQ0_*`, `HUBP1_*`, `DSCL0_*`, `CNVC_CFG0_*`, and `CM0_*`.
- Whole-file consistency for repeated pipe/DPP instances requires neighboring chunks that cover other HUBP/DPP/CM instances and the file guard/prologue/epilogue.
