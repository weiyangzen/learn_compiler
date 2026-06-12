# Chunk Research: chunk_21ea03e51497_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`  
Line range: 3624-7463

## Scope And Purpose

This chunk is part of the generated DCE 6.0 register field mask/shift header for AMD display hardware. It contains preprocessor constants only: each register field is represented by a `<REGISTER>__<FIELD>_MASK` constant and a matching `<REGISTER>__<FIELD>__SHIFT` constant. These constants are consumed by display, GPIO, interrupt, framebuffer, DP, HDMI, and power-management code to build or decode MMIO register values.

The range begins inside the `DC_GPIO_GENLK_MASK` definition group and ends inside the `HDMI_INFOFRAME_CONTROL0` group. There are no functions, structs, enums, runtime branches, or local storage in this chunk.

## APIs And Generated Interfaces

The public interface exported by this chunk is a large set of C preprocessor macros for DCE 6.0 bit fields. Major register families covered here include:

- GPIO and hotplug pins: `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_I2CPAD_*`, `DC_GPIO_PWRSEQ_*`, `DC_GPIO_SYNCA_*`, and `DC_HPD1_*` through `DC_HPD6_*`.
- Display controller I2C/DDC: `DC_I2C_ARBITRATION`, `DC_I2C_CONTROL`, `DC_I2C_DATA`, `DC_I2C_DDC1_*` through `DC_I2C_DDC6_*`, `DC_I2C_DDCVGA_*`, `DC_I2C_INTERRUPT_CONTROL`, `DC_I2C_SW_STATUS`, and `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3`.
- Display clocks, reset, memory power, and debug: `DCI_*`, `DCIO_*`, `DCO_*`, `DCP_*`, `DCPG_*`, `DENTIST_DISPCLK_CNTL`, `DISPCLK_*`, `DOUT_*`, and many `*_TEST_DEBUG_*`/`*_DEBUG*` registers.
- LUT, gamma, gamut, dither, and formatter state: `DC_LUT_*`, `DEGAMMA_CONTROL`, `DENORM_CONTROL`, `FMT_*`, and `GAMUT_REMAP_*`.
- Interrupt and microcontroller state: `DISP_INTERRUPT_STATUS*`, `DMCU_*`, `DMCU_INTERRUPT_*`, `DMCU_RAM_ACCESS_CTRL`, and `DMCU_UC_*`.
- Memory/display pipe arbitration: `DMIF_*`, `DPG_PIPE_*`, and related urgency/stutter control fields.
- Digital output and DisplayPort: `DIG_*`, `DP_AUX*_DEBUG_*`, `DP_DPHY_*`, `DP_DTO*`, `DP_LINK_*`, `DP_MSA_*`, `DP_MSE_*`, `DP_SEC_*`, `DP_STEER_FIFO`, and `DP_VID_*`.
- DVO, frame-buffer compression, VGA legacy, and graphics surface programming: `DVO*`, `FBC_*`, `GEN*`, `GRA00` through `GRA08`, `GRPH8_*`, and `GRPH_*`.
- HDMI audio/video packet programming at the end of the range: `HDMI_ACR_*`, `HDMI_ACR_PACKET_CONTROL`, `HDMI_AUDIO_PACKET_CONTROL`, `HDMI_CONTROL`, `HDMI_GC`, `HDMI_GENERIC_PACKET_CONTROL0/1`, and the first visible fields of `HDMI_INFOFRAME_CONTROL0`.

Callers typically use these definitions either directly with bit operations or through AMD helper macros such as `REG_SET_FIELD`/`REG_GET_FIELD`, which depend on the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.

## Control Flow

There is no executable control flow in this chunk. The only "flow" is declarative ordering by hardware register block. Consumers impose runtime behavior by:

- Reading an MMIO register with `RREG32`, clearing or setting these masks, then writing the result with `WREG32`.
- Encoding field values with `value << <REGISTER>__<FIELD>__SHIFT`, often combined with a mask.
- Using helper macros that resolve a register/field pair into the corresponding mask and shift definitions.

Visible consumer examples elsewhere in the tree include HPD enable/ack/polarity handling, display interrupt status tables, HDMI packet programming, DP secondary packet control, graphics surface format setup, and GPIO pin translation.

## State And Data Flow

This header owns no mutable state. The state described by the macros is hardware state in DCE 6.0 MMIO registers. Data flow is from symbolic field names to numeric constants:

- `*_MASK` constants identify which bits in a 32-bit register hold a field.
- `*__SHIFT` constants identify the low-bit position used to encode or decode the field.
- Single-bit fields are used as boolean enable, status, ack, reset, pending, or interrupt bits.
- Multi-bit fields encode timing values, DDC line selection, I2C transaction counts, LUT indices/data, clock settings, memory tiling format, DP/HDMI packet line numbers, and display pipe arbitration parameters.

Important state families represented in this chunk include HPD connection/RX interrupt state, I2C transaction/arbitration state shared with DMCU, display interrupt status for up to six display pipes, DMCU-to-host and host-to-DMCU interrupt state, graphics primary/secondary surface addresses and update locks, frame-buffer compression state, and HDMI ACR/infoframe/audio packet state.

## Dependencies

This chunk depends on the rest of `dce_6_0_sh_mask.h` for the include guard and adjacent register field definitions. It also pairs with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h`, which defines the `mm...` register offsets that these field masks are applied to.

Known include consumers of this header include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce60/*`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce60/*`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce60/*`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce60/*`

Runtime correctness depends on the DCE 6.0 hardware register specification, the generated register offset header, and the AMD register helper macros that assume the exact naming convention.

## Risks And Edge Cases

The range starts at a `__SHIFT` line whose corresponding mask is outside the chunk. Any per-chunk consumer must treat the first visible definition as incomplete context for `DC_GPIO_GENLK_MASK__DC_GPIO_GENLK_CLK_PD_DIS`.

The range ends at `HDMI_INFOFRAME_CONTROL0__HDMI_AVI_INFO_CONT_MASK`; the matching shift and additional HDMI infoframe/status/VBI fields continue after this chunk. HDMI packet programming must not be documented as complete from this range alone.

Several names contain repeated words such as `*_MASK_MASK`, which is intentional: the register field itself is named `..._MASK`, and the generated suffix adds `_MASK`. Manual cleanup would break callers that use generated names.

Some register groups are repeated per instance (`DC_HPD1` through `DC_HPD6`, DDC1-DDC6/DDCVGA, DP AUX1-AUX6, `DISP_INTERRUPT_STATUS_CONTINUE*`). Instance offsets and array indexing in callers must match the same hardware ordering as these macro names.

Bit values are hard-coded hardware ABI. An incorrect mask or shift can produce display hotplug failures, I2C/DDC hangs, lost display interrupts, invalid framebuffer tiling/format setup, bad HDMI/DP audio/video packets, or unsafe power/reset sequencing.

The file has a generated style with occasional duplicate or variant definitions, for example repeated `GRPH_CONTROL__GRPH_ARRAY_MODE_MASK` formatting later in the range. Consumers normally rely on the preprocessor accepting identical redefinitions; changing one copy without the other would be risky.

## Unresolved Cross-Chunk References

Earlier chunks contain the file header, include guard, audio formatter fields, generic GPIO/DDC fields, CRTC fields, and the missing mask paired with the first visible shift in this chunk.

Later chunks continue HDMI infoframe/status/VBI definitions and then other DCE register families. The full HDMI programming surface is not visible here.

The semantic meaning of many numeric field encodings is not defined in this header. Values such as `GRPH_DEPTH_*`, `GRPH_FORMAT_*`, DP/HDMI mode values, I2C status encodings, and DMCU interrupt meanings are defined or interpreted in other AMD display headers, driver source, and hardware documentation.

The actual MMIO offsets (`mmDC_HPD1_CONTROL`, `mmGRPH_CONTROL`, `mmHDMI_ACR_PACKET_CONTROL`, and similar) are in `dce_6_0_d.h`, outside this chunk. This chunk only supplies the bit layout within those registers.
