# Chunk Research: chunk_c3ad7d03d138_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 51088-53440

## Scope

This chunk is a generated-style slice of the DCN 3.5 shift/mask register header. It defines preprocessor constants for register field bit positions (`__SHIFT`) and field masks (`_MASK`). There are no functions, structs, enums, storage objects, conditionals, or executable statements in the requested range.

The range begins in the middle of the `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27` field group and ends in the middle of the `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` field group. The visible body covers display timing, DP/HDMI link and stream encoders, DSC, DIO/DCIO/GPIO control, DLPC, DPIA MU, and Azalia/AFMT audio packet fields.

## APIs And Data Defined

This header exports compile-time field metadata consumed by AMD display register helper macros. The API surface is the naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`: mask for the same field in the 32-bit register value.

Major visible register families:

- `MPCC_MCM3` fields for the tail of 1D LUT RAMB region 26/27, complete region pairs 28/29 through 32/33, and `MPCC_MCM_MEM_PWR_CTRL` fields for shaper, 3D LUT, and 1D LUT memory power force/disable/low-power/state bits.
- `OPP_TOP_CLK_CONTROL` and `OPTC_DLPC_CONTROL` single-register fields for clock gating and DLPC snapshot muxing.
- `OTG0` through `OTG3` fields for vertical count stop, DLPC resync/snapshot, long vblank status, CRC window readback for CRC0/CRC1 windows A/B on X/Y axes, and DRR vcount tracking.
- `DP0` through `DP4` fields for VBID MSA transmission, MSE SAT encryption controls/status for six slots, ALPM scrambled-zero behavior, stream/link symbol counters, and link cycle counter controls.
- `DIG0` through `DIG4` fields for front-end/back-end mode, clock enables, soft resets, clock-on status bits, FIFO maximum level, HDMI Dolby Vision/TMDS controls, and stream mapper link target.
- `AFMT0` through `AFMT5` fields for audio content protection packet type/dependent bytes and blank test-data enable.
- `DIO`, `DC`, `DCIO`, `UNIPHYA` through `UNIPHYE`, `INTERCEPT`, and `PWRSEQ0/1` fields for DPIA muxing, DDC I2C clock enables, DCN/DIO status, DIO clock gating, PSP interrupt status/clear, stream mapping, PHY channel crossbar enables, DLPC reset/intercept state, GPIO drive strength/impedance, and panel power-sequence GPIO control.
- `DSCC0` through `DSCC3` and `DSC_TOP0` through `DSC_TOP3` fields for DSC config, interrupt status/enable, FGCG reporting disable, dynamic DSCCLK clock gating, and DSC debug/test clock mux.
- `HDMI_*` and `HDMI_TB_ENC_*` fields for HDMI link encoder enable/reset/clocking, FRL lane training and jitter/meter-buffer controls, stream encoder clock/input/FIFO controls, FRL and borrow-buffer memory power controls, metadata and VBI packet controls, generic packet controls 0-2 for generic packets 0-14, generic packet line references, ACR CTS/N fields and status, buffer levels, active/blank timing, CRC controls/results, encryption, mode, and input FIFO status.
- `DP_STREAM_ENC0` through `DP_STREAM_ENC3`, `DP_SYM32_ENC0` through `DP_SYM32_ENC3`, and `DP_DPHY_SYM320/321` fields for stream FIFO max level, MSA transmission enable, BS/LLCP/cycle counters, DPHY SAT VC encryption settings/status, encryption/cipher error status, and short last TPS2 period.
- `DLPC_*` fields for DLPC enablement across OTG/OPP/MPCC/DWB/DISPCLK/RAMP domains, current count, snapshot, power-up, OTG resync, ZSC/LONO power-up, spare, and counter initialization.
- `DPIA_*` fields for global and per-port MU clock/reset control, TPI status and max credit count, interrupt status/control/local ack, microsecond reference control, hidden port adapter status, glue I/O enable, six performance counter controls, performance index/data, and spare.
- `AZALIA_F2` and `AZF0ENDPOINT0` through partial `AZF0ENDPOINT5` fields for audio content protection index/data, packet enable, type/dependent bytes, AI support, and endpoint FGCG reporting disable.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish an MPCC MCM 1D LUT RAMB region pair and memory power-control section.
2. Define OTG timing/CRC/readback groups for OTG0-OTG3.
3. Alternate DP and DIG encoder groups for instances 0-4.
4. Define AFMT0-4 audio packet fields, DIO/DCIO/GPIO/UNIPHY/PWRSEQ fields, and DSC/DSCC fields.
5. Define HDMI link, FRL, stream, and TMDS/TERB encoder fields, followed by AFMT5.
6. Define DP stream/SYM32/DPHY, DLPC, DPIA MU/perf, and Azalia endpoint fields.

Runtime sequencing, polling, locking, and write ordering live in consumers that include this header and pair these masks with register offsets.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver state, or perform synchronization.

The constants indirectly affect hardware state when driver code uses them with MMIO helpers. A wrong shift or mask in this range can corrupt field writes or reads for display pipeline memory power state, timing generator status, DP/HDMI link encoding, DSC interrupts, GPIO/power sequencing, DPIA mux and MU control, or audio packet metadata.

Several fields are status/readback-oriented (`*_STATUS`, `*_READBACK`, `*_PENDING`, `*_ERROR`, `*_RESET_DONE`, `*_CALIBRATED`, `*_ACTIVE`), while others are control bits (`*_ENABLE`, `*_RESET`, `*_DIS`, `*_FORCE`, `*_INT_EN`). The header itself does not encode access type, so consumers must know which fields are read-only, write-one-to-clear, sticky, double-buffered, or timing-sensitive.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h` supplies the matching `mm*` register offsets and base indices for these field definitions.
- DCN 3.5 display code includes this header from `display/dmub/src/dmub_dcn35.c`, `display/dc/irq/dcn35/irq_service_dcn35.c`, and `display/dc/resource/dcn35/dcn35_resource.c`.
- Register helper macros in AMD display code depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` spellings to build field read/write operations.
- The broader AMDGPU display stack supplies register-access wrappers, SOC/IP base addressing, instance tables, link/encoder resource mapping, IRQ handling, and DMUB/DC resource setup. This chunk only supplies field layout constants.
- The generated register database or silicon documentation is the external source of truth for field positions and masks; the local source alone cannot prove that the field layout matches hardware.

## Risks And Invariants

- Boundary risk: the first line is only the `REGION27_NUM_SEGMENTS__SHIFT` entry for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27`; the earlier shift entries for region 26 and region 27 LUT offset are before this chunk.
- Boundary risk: the chunk ends after three shift entries for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`; its remaining shifts, masks, and endpoint FGCG field are after this chunk.
- Shift/mask pairs must stay synchronized. Most complete fields in this range have one shift and one mask; partial boundary groups do not.
- Repeated instance families (`OTG0-3`, `DP0-4`, `DIG0-4`, `DSCC/DSC_TOP0-3`, `DP_SYM32_ENC0-3`, `DPIA_PORT0-3`, `AZF0ENDPOINT0-4`) rely on generated consistency. Instance-number copy errors are hard to detect because many masks are identical across instances.
- Several fields span high bits, including `0x80000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations when composing or extracting values.
- Field names such as `OTG_DRR_CONTOL2` preserve hardware/header spelling. Renaming to a corrected spelling would break existing macro consumers.
- The chunk mixes control and status definitions without type information. Incorrectly writing status or readback masks, or polling control-only fields, would be a consumer-side bug not prevented by this header.
- HDMI generic packet controls are dense and repetitive across packet indices 0-14. Off-by-one field use can direct packets to the wrong slot, line reference, immediate-send bit, or pending bit.
- Global DIO/DCIO/GPIO/DLPC/DPIA controls can affect multiple display outputs or USB-C/DPIA paths, unlike per-link DP/DIG/OTG fields.

## Unresolved Cross-Chunk References

- The earlier `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27` shift definitions are before line 51088.
- The rest of `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`, later `AZF0ENDPOINT5` masks, and subsequent Azalia endpoint groups are after line 53440.
- Matching register offsets, `_BASE_IDX` values, and any register block comments live in `dcn_3_5_0_offset.h` and other chunks of this file.
- Field access semantics such as read-only, write-one-to-clear, double-buffering, reset values, valid enum values, and required sequencing are not present in this macro-only slice.
- File-level license, include guard, earlier/later generated register groups, and final `#endif` are outside the requested line range.
