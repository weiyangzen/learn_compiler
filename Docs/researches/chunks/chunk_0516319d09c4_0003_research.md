# Chunk Research: chunk_0516319d09c4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 5220-7848

## Scope

This chunk is a generated AMD DCN 3.0.1 ASIC register-offset header slice. It contains C preprocessor constants only, not executable code. The visible content maps generated `mm...` register names to 32-bit register offsets and maps the companion `mm..._BASE_IDX` names to a base-index selector, almost always `2` in this range.

The range starts in the middle of the DPP2 color-management (`CM2`) address block, at `mmCM2_CM_SHAPER_RAMA_REGION_14_15`, and continues through DPP3, OPP, OPTC, DIO, AUX, VPG, AFMT, DME, and the beginning of DIG0 HDMI register definitions. It ends on `mmDIG0_HDMI_GC` at line 7848 before that register's `_BASE_IDX` companion on the next line.

Within the requested line range there are 2,401 visible `#define` lines: 1,201 register-offset macros and 1,200 `_BASE_IDX` macros. The one-register imbalance is caused by the chunk ending between `mmDIG0_HDMI_GC` and `mmDIG0_HDMI_GC_BASE_IDX`.

## APIs And Data Defined

This chunk exports generated preprocessor constants with two related forms:

- `mm<block>_<register>` gives the ASIC register offset used by AMD display register-access helpers.
- `mm<block>_<register>_BASE_IDX` gives the base segment index used with the offset when building a concrete MMIO address.

No C functions, structs, enums, inline helpers, or runtime APIs are defined here. The macros are an input contract for register-list macros and low-level display code that expect exact generated names.

The visible source starts with the tail of the `CM2` color-management shaper table. It includes shaper RAM A region entries 14-33, all RAM B start/end/region entries, `CM2` memory-power status/control, 3D LUT index/data/read-write/output-normalization registers, and test-debug index/data registers.

The DPP3 group covers:

- `DPP_TOP3`: DPP control, soft reset, CRC values/control, and host-read control.
- `CNVC_CFG3`: surface pixel format, format conversion bias/scale, color keyer, alpha LUT, pre-dealpha/realpha, pre-CSC A/B coefficients, coefficient format, and pre-degamma.
- `CNVC_CUR3`: cursor surface address, control, position, hotspot, and color registers.
- `DSCL3`: scaler mode/taps/ratio/init/filter/tap/readback/manual-replicate/round-offset/control and memory-power registers.
- `CM3`: a full color-management block with post-CSC, gamut remap, bias, gamma correction RAM A/B, blending gamma RAM A/B, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM A/B, 3D LUT, and test-debug registers.
- `DC_PERFMON13`: DPP3 performance counter and monitor registers.

The OPP section defines four repeated output-pixel-processing instances, each with format (`FMT0`-`FMT3`), display pattern generator (`DPG0`-`DPG3`), OPP buffer (`OPPBUF0`-`OPPBUF3`), OPP pipe control, and OPP pipe CRC registers. It also includes shared OPP top clock/ABM control, DSCRM DSC-forwarding config for DSCRM0-2, and `DC_PERFMON14`.

The OPTC section defines output timing/composition registers:

- `ODM0`-`ODM3`: memory-power, combiner control, pixel-count output, slice width, memory control, status, and debug control for each ODM instance.
- `OTG0`-`OTG3`: timing generator totals, blanking and sync windows, trigger controls, flow/count/status/stereo/snapshot/update-lock/master-enable/vertical-interrupt/CRC/static-screen/3D/GSL/master-update/DRR/DTO/request/DSC-start/pipe-update/spare registers for four timing generators.
- Shared OPTC miscellaneous registers for memory power, GSL source selection, timing double buffer, `OPTC_INPUT_GLOBAL_CONTROL`, `DWB_SOURCE_SELECT`, and `DC_PERFMON15`.

The DIO section defines display I/O sideband and link-support registers:

- `DC_I2C`: DDC I2C control, arbitration, interrupt, software status, DDC1-DDC4 hardware status, speed/setup, transaction slots, data, EDID detect, and read-request interrupt.
- `DIO`: scratch registers, memory-power status/control, clock control, power-management, DIG soft reset, HDMI RX status timer, and generic interrupt message/clear.
- `HPD0`-`HPD3`: HPD interrupt status/control, HPD control, fast-train control, and toggle-filter control.
- `DC_PERFMON16`: DIO performance counter and monitor registers.
- `DP_AUX0`-`DP_AUX3`: AUX control, software/arb/interrupt/status/data registers, DPHY TX/RX control/status, GTC sync control/status/error registers, controller status, and PHY wake control.

The range then begins DIG0-related packet/audio/encoder blocks:

- `VPG0`: generic packet access/data, GSP frame/immediate update, generic status, memory power, ISRC access/data, and MPEG info registers.
- `AFMT0`: VBI and audio packet controls, audio info/channel-status registers, audio CRC, ramp controls, status, infoframe control, interrupt status, audio source control, and memory power.
- `DME0`: DME control and memory control.
- `DIG0`: front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, ending at `HDMI_GC`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated declaration order, grouped by `// addressBlock:` and `// base address:` comments.

The indirect consumer flow is:

1. A DCN 3.0.1 display component includes `dcn_3_0_1_offset.h`, usually with the matching `dcn_3_0_1_sh_mask.h`.
2. Register-list macros expand generated names such as `mmOTG0_OTG_CONTROL` or `mmDP_AUX0_AUX_CONTROL` into register table initializers.
3. Runtime helper macros/functions such as `REG_OFFSET`, `REG_READ`, `REG_WRITE`, `REG_SET`, `REG_UPDATE`, or field helpers combine the offset macro, the base-index macro, and shift/mask definitions from the companion header.
4. The resulting MMIO accesses program or query display hardware.

The only direct include observed in this repository slice is `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`, which includes both this offset header and the matching shift/mask header. That specific file uses common DMUB register-list expansion; many macros in this chunk may instead be consumed through other DCN generation-specific display tables or through names that are shared with adjacent generated headers.

## State And Data Effects

The macros allocate no storage and mutate no state by themselves. Their state effect is entirely through downstream register access performed by display code after macro expansion.

The constants describe hardware-visible state for:

- DPP color processing: CSC/gamut remap, gamma correction, blending gamma, shaper LUT/RAMs, 3D LUTs, HDR multiplier, dealpha, coefficient formats, and memory power.
- DPP viewport conversion and scaling: pixel format, format conversion, pre-CSC, cursor, DSCL scaler ratios/taps/filters, and scaler memory power.
- OPP formatting and output processing: component clamps, dynamic expansion, bit depth, dithering seeds, 4:2:0/4:2:2 formatting, pattern generation, OPP buffer, OPP pipe routing, and CRC capture.
- Timing and composition: ODM combine state, OTG timing totals/sync/blanking, trigger and update lock state, vertical interrupt positions, CRC windows/results, DRR timing, GSL/master update, DSC start position, and pipe update status.
- Display I/O sideband: DDC I2C transactions, HPD detection/interrupts, AUX transactions and PHY status, DIO memory/clock/power, HDMI RX status timing, and generic DIO interrupts.
- DIG0 stream packet/audio state: VPG generic packets and ISRC/MPEG info, AFMT audio/infoframe/CRC/ramp/status, DME control, and the first DIG0 HDMI controls.
- DC performance counters for DPP2, DPP3, OPP, OPTC, and DIO blocks.

The dominant invariant is name/value pairing: every complete register macro in this generated header normally has an immediately following `_BASE_IDX` macro. Complete blocks in this chunk follow that pattern with base index `2`; the final `mmDIG0_HDMI_GC` companion falls outside the requested range.

## Dependencies

- The file-level include guard, license, generator context, and earlier address blocks are outside the requested range.
- The matching `dcn_3_0_1_sh_mask.h` header supplies field shifts and masks for the register names defined here. Offsets alone are not enough for field-level updates.
- DCN base-address macros and register-access helper infrastructure are outside this chunk. Consumers typically need base segment definitions, register list macros, and helper macros such as `REG_OFFSET` or `FD_MASK`/`FD_SHIFT`.
- Generated register names are coupled to AMD's hardware register database. The semantic meaning, reset value, access mode, and side effects of each hardware register are not described in this offset header.
- Repeated instance groups depend on exact naming symmetry: DPP2/DPP3, FMT/DPG/OPPBUF/OPP pipe instances 0-3, ODM0-3, OTG0-3, HPD0-3, and DP_AUX0-3 must stay aligned with their corresponding hardware instance numbering.
- The chunk uses only the C preprocessor. There are no include-time type dependencies visible inside the requested lines.

## Risks And Invariants

- The chunk is not logically self-contained. It starts inside the `CM2` address block and ends inside the `DIG0` address block.
- The final `mmDIG0_HDMI_GC` line lacks its `_BASE_IDX` within this range. Any chunk-local parser that assumes all register macros are paired inside the same chunk will report a false missing companion unless it checks the next chunk.
- Macro names are part of a generated hardware ABI for the driver. Renaming or deleting a macro can break compile-time register-list expansion even if no direct textual reference is visible in a simple search.
- Offset correctness is critical. A wrong offset can program the wrong MMIO register while still compiling cleanly, causing display timing, color processing, AUX/I2C/HPD, audio packet, or power-management failures.
- Instance repetition is mechanically fragile. The FMT/DPG/OPPBUF/OTG/AUX/HPD blocks repeat with regular offsets but different base addresses; copy or generation drift can silently route programming to the wrong pipe, timing generator, or connector sideband block.
- Several visible registers are status, interrupt, pending, CRC, or power-control registers. Incorrect offsets may acknowledge the wrong event, poll the wrong status bit container, or leave hardware in an unexpected power state.
- Color and LUT programming registers (`CM2`, `CM3`) are especially sensitive to index/data pairing. A bad offset for index, data, write-enable, normalization, or RAM region controls can produce valid-looking but visibly wrong color output.
- DIO sideband offsets are connector-sensitive. Errors in DDC I2C, HPD, AUX, or PHY wake registers can affect monitor detection, EDID reads, DisplayPort AUX transactions, or link training.
- Cross-generation reuse is risky. Similar macro names exist in DCE/DCN 2.x/3.x headers, but offsets can differ by ASIC generation and instance.

## Unresolved Cross-Chunk References

- Lines before 5220 contain the beginning of the `dce_dc_dpp2_dispdec_cm_dispdec` address block and earlier `CM2` registers, including shaper offsets, scales, LUT controls, and early RAM A region entries.
- The `CM2` block's `// addressBlock:` and `// base address:` comments are before this chunk; the last visible prior base address is `0xb58`.
- Lines after 7848 continue the `DIG0` block, beginning with `mmDIG0_HDMI_GC_BASE_IDX`, then additional HDMI generic packet controls, ACR values/status, AFMT count, DIG backend enable/control, TMDS controls, and later DIG0 registers.
- The complete `DIG0`, later DIG instance blocks, and any DIO DP/HDMI link-encoder tables that consume these offsets are outside the requested range.
- Field-level semantics for all registers require the companion shift/mask header and, for full confidence, the AMD hardware register specification or generator input.
- Runtime code that maps DC pipe/link objects to these generated register instances is outside this chunk, so this report cannot prove which visible offsets are actively used for a given DCN 3.0.1 product path.
