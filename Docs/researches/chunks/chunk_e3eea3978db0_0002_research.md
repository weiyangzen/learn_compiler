# Chunk Research: chunk_e3eea3978db0_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h`
Line range: 3030-5712

## Purpose And Format

This chunk is the final 2683 lines of the AMD DCE 8.0 register-address header. It is not executable code; it is a compile-time address map used by AMDGPU and DC display code to name memory-mapped registers and indexed-register offsets.

The range contains 2681 `#define` records, split into:

- 2318 `mm*` macros for direct memory-mapped register addresses.
- 363 `ix*` macros for indexed register selectors or indirect codec/VGA/AUX offsets.
- One closing include guard at line 5712: `#endif /* DCE_8_0_D_H */`.

The chunk starts mid-family at line 3030 with `mmDIG6_AFMT_ISRC2_0`, while the generic `mmAFMT_ISRC2_0` and lower DIG aliases are in the preceding chunk. It then continues through audio/HDMI formatting, DisplayPort, AUX, display microcontroller, DVO/FBC/FMT/LB/SCL/VGA/DMIF/Azalia/BLND/SI/CNV/SISCL/XDMA register blocks and reaches file end.

## API Surface Visible In This Chunk

The visible API surface is a large set of preprocessor constants. Downstream code includes this header and passes these constants to AMD register access helpers such as `RREG32`, `WREG32`, `dm_read_reg`, `dm_write_reg`, or DC register-table macros. The macros provide stable symbolic names for DCE 8.0 hardware addresses; they do not provide bit masks, shifts, accessors, or type safety.

Major register families in this chunk include:

- AFMT/HDMI/DIG/TMDS/LVDS output formatting: `mmAFMT_*`, `mmHDMI_*`, `mmDIG*_AFMT_*`, `mmDIG*_HDMI_*`, `mmDIG_BE_*`, `mmTMDS_*`, `mmLVDS_DATA_CNTL`, and `mmDIG_LANE_ENABLE` cover infoframes, ISRC/AVI/MPEG/generic packets, HDMI audio clock regeneration, audio status/control, TMDS control characters, digital backend enablement, and lane enablement.
- Display output common registers: `mmDOUT_SCRATCH*`, HPD status/control/filter registers for HPD1-HPD6, DDC and generic I2C registers, display interrupt status continuation registers, DOUT power/timer/test-debug registers, and stereo sync selection.
- DP AUX indexed debug selectors: `ixDP_AUX1_DEBUG_*` through `ixDP_AUX6_DEBUG_*` expose per-AUX debug indices with channel-specific numeric ranges.
- DMCU register block: `mmDMCU_*`, `mmDC_DMCU_SCRATCH`, master/slave communication registers, and perfmon interrupt mask/status registers define display microcontroller firmware loading, memory access, interrupts, event triggers, clock gating, and host/uC mailbox state.
- DisplayPort stream/link blocks: `mmDP_*` plus `mmDP0_` through `mmDP6_` aliases cover link control, pixel format, MSA/colorimetry/timing, video M/N, DPHY training/symbol/scramble/CRC, secondary-data framing/audio/timestamp packets, MST rate/allocation controls, and DP test-debug index/data.
- AUX channel blocks: `mmAUX_*` plus `mmDP_AUX0_` through `mmDP_AUX5_` aliases define control, arbitration, interrupt/status/data, DPHY TX/RX, and GTC sync registers.
- DVO and FBC: `mmDVO_*` exposes digital video output control/status/CRC registers; `mmFBC_*` exposes framebuffer compression control, status, debug, LUT, and CSM region registers.
- FMT output formatter instances: `mmFMT_*` plus `mmFMT0_` through `mmFMT5_` aliases cover component clamp, dynamic expansion, control, forced output data, bit depth, dithering seeds/patterns, CRC, debug, and test-debug registers.
- LB line-buffer instances: `mmLB_*` plus `mmLB0_` through `mmLB5_` aliases cover data format, memory sizing/control, vertical counters/status, vblank/vline interrupts, sync reset, keyer colors, buffer urgency/status, MVP-related controls, debug, and test-debug registers.
- MVP shared block: `mmMVP_*` covers multi-view/flip FIFO/control/status, keyer, CRC, receive counters, debug, and test-debug registers.
- SCL scaler instances: `mmSCL_*` plus `mmSCL0_` through `mmSCL5_` aliases cover coefficient RAM selection/data, mode/tap/control, bypass and replication, horizontal/vertical filter setup, viewport and overscan, update, sharpness/ALU, mode-change detection/mask, coefficient conflicts, and debug/test-debug registers.
- Legacy VGA register access: `mmGEN*`, `mmDAC_*`, `mmSEQ8_*`, `ixSEQ*`, `mmCRTC8_*`, `ixCRT*`, `mmGRPH8_*`, `ixGRA*`, `mmATTR*`, `ixATTR*`, `mmVGA_*`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`, and `ixVGADCC_DBG_DCCIF_C` cover VGA indexed ports, sequencer/CRTC/graphics/attribute indices, display pipe VGA controls, status, interrupts, debug, and test access.
- DMIF/DPG pipe-gating and watermark registers: `mmDPG_*` plus `mmDMIF_PG0_` through `mmDMIF_PG5_` aliases cover pipe arbitration, watermark masking, urgency, DPM, stutter, NB P-state change, repeater programming, and debug/test-debug registers.
- Azalia/HD-audio register and codec-index spaces: `mmAZROOT_*`, `ixAZALIA_F2_*`, `mmCC_RCU_DC_AUDIO_PORT_CONNECTIVITY`, `mmAZALIA_*`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `ixAZALIA_FIFO_*`, and `ixAZALIA_F0_*` cover HDA root/function/converter/pin parameters, audio descriptors, sink info, immediate command interfaces, stream/endpoint index-data pairs, response rings, CORB/RIRB, DMA position, wall clock, and codec pin controls.
- BLND blend blocks: `mmBLND_*`, `mmSM_CONTROL2`, `mmPTI_CONTROL`, and `mmBLND0_` through `mmBLND5_` aliases expose blending control, updates, underflow interrupt, vertical-update locks, update status, and debug/test-debug registers.
- SI/CNV/SISCL surface input and converter/scaler blocks: `mmSI_*`, `mmCNV_*`, and `mmSISCL_*` cover surface input enable/debug, converter mode/window/source size/update, CSC coefficients/round/clamp, converter CRC/test-debug, and SISCL coefficient/filter/clamp/overflow/backpressure/debug registers.
- XDMA display-side registers: `mmXDMA_*` covers MC/PCIe client config, local tiling, interrupt, clock gating, memory power, BIF/interface status, performance status, test-debug, RBBMIF read/write control, page-generator control/data/status, and always-on debug registers.

The alias pattern is important: a generic macro usually names instance 0, while prefixed aliases name per-instance addresses. For example, DP uses `mmDP_*` and `mmDP0_` through `mmDP6_`; FMT/LB/SCL/BLND/DMIF use six pipe instances; AFMT/HDMI/TMDS/DIG use seven DIG instances. Many drivers also use a generic base macro plus a runtime offset instead of selecting a numbered alias directly.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is compile-time substitution:

1. A C file includes `dce_8_0_d.h`, usually with `dce_8_0_sh_mask.h`.
2. The preprocessor replaces a register symbol such as `mmAFMT_AUDIO_SRC_CONTROL` or `mmDPG_PIPE_STUTTER_CONTROL` with its numeric address.
3. Driver code passes the address to register read/write helpers, often adding a pipe, DIG, AFMT, DMIF, AUX, or endpoint offset.
4. Bit masks and shifts from the sibling `_sh_mask.h` header are applied to the value read from or written to the address.

The ordering in the chunk follows generated hardware-block groupings rather than C control flow. It progresses from digital output/audio packet registers to common DOUT/HPD/I2C state, DMCU, DP/AUX, formatter/line-buffer/scaler blocks, legacy VGA and DMIF, Azalia audio, blend, SI/CNV/SISCL, and XDMA. Line 5712 closes the include guard and the file.

## State And Invariants

The encoded state is the DCE 8.0 hardware register map:

- Macro names are the stable API. A change in spelling breaks includes and register-table initializers even if the numeric address remains unchanged.
- Numeric values are hardware contract values. A wrong address can redirect reads/writes to an unrelated display register.
- The `mm` namespace denotes direct MMIO addresses in this header; the `ix` namespace denotes indexed offsets used through an index/data pair or indirect space.
- Alias groups must stay internally consistent. The generic macro and instance 0 alias normally share the same address, while later instances advance by the block stride for that hardware family.
- Per-family instance counts differ: AFMT/HDMI/DP/DIG expose DIG0-DIG6 or DP0-DP6 aliases; AUX exposes AUX0-AUX5 direct register aliases plus AUX1-AUX6 debug-index groups; FMT/LB/SCL/DMIF/BLND expose six pipe instances; Azalia exposes six stream aliases and seven endpoint aliases.
- This file only maps addresses. Field-level semantics, reset values, masks, write-one-to-clear behavior, and polling requirements must be read from companion mask headers and driver code.

## Dependencies

Direct users visible in the tree include AMDGPU ASIC and display code that includes this header together with `dce/dce_8_0_sh_mask.h`, such as `cik.c`, `gmc_v7_0.c`, `gfx_v7_0.c`, `dce_v8_0.c`, DCE80 DC resource/timing/GPIO/IRQ/HW-sequence files, and CI power-management code.

Semantic dependencies include:

- Register access helpers in AMDGPU/DC code (`RREG32`, `WREG32`, `dm_read_reg`, `dm_write_reg`, and register-table macros) that consume the numeric addresses.
- Sibling mask/shift definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`.
- Runtime offset tables and objects such as CRTC pipe offsets, DIG/AFMT offsets, DMIF pipe offsets, AUX channel offsets, and Azalia endpoint/stream offsets.
- Hardware-family assumptions for DCE 8.0/CIK display blocks. The same-looking register names in DCE 10/11 headers may have different addresses or instance counts.

## Risks

- The range begins mid-AFMT group. Any merged report must consult the previous chunk before concluding the full AFMT ISRC surface.
- Address aliases can be mistaken for duplicate mistakes. Many repeated values are intentional aliases for generic instance 0 and explicitly numbered instance 0.
- Instance stride assumptions are easy to overgeneralize. Different families use different base addresses and gaps; consumers should use the provided aliases or driver-maintained offsets instead of deriving addresses blindly.
- `ix*` values are not direct MMIO addresses. Treating indexed Azalia, AUX, VGA, or codec offsets like `mm*` registers would access the wrong space.
- Some register names are debug/test or status/control pairs where writes may have side effects. This address table does not mark read-only, write-one-to-clear, lock/update, or polling requirements.
- Legacy VGA macros use small port-like values and indexed register selectors. They do not follow the higher DCE display-block address layout.
- The chunk includes both old display paths and newer DC-facing blocks. Cross-family reuse in DCE 10/11 or DCN code should be checked against that generation's own register header.
- Manual editing is high risk because generated register maps are broad and repetitive; a single wrong digit in an address or alias prefix can compile cleanly but corrupt hardware programming.

## Unresolved Cross-Chunk References

- Lines before 3030 are needed to complete the AFMT ISRC1/ISRC2 block that is already in progress when this chunk starts.
- Earlier chunks are needed for the first half of `dce_8_0_d.h`, including pipe power-gating, backlight/ABM, CRTC, DCP, GRPH, cursor, and other display-core register families not visible here.
- The sibling `dce_8_0_sh_mask.h` is required to explain field names, masks, shifts, and bit-level semantics for every address in this chunk.
- Driver users are needed to resolve which aliases are actively used versus present for generated completeness, and which runtime offsets correspond to DIG, AFMT, CRTC, DMIF, SCL, LB, BLND, AUX, and Azalia endpoint instances.
- Hardware documentation or generated register metadata would be needed to validate access type, reset values, side effects, and whether each debug/test register is safe outside diagnostic paths.
