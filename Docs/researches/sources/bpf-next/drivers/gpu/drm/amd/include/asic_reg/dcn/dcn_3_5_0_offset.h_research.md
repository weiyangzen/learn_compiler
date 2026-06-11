# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h/chunk-65ad40ba3eb7-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h/chunk-65ad40ba3eb7-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h/chunk-65ad40ba3eb7-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h/chunk-65ad40ba3eb7-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h/chunk-65ad40ba3eb7-00005-of-00006_research.md` |
| 6 | 1310720-1546033 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h/chunk-65ad40ba3eb7-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-65ad40ba3eb7-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

This chunk is a hardware register offset header for AMD DCN 3.5.0 display/audio blocks. It contains only preprocessor constants: register/indirect-register names mapped to numeric offsets plus companion `_BASE_IDX` values for register access address spaces. There are no functions, structs, includes, or runtime logic in the visible portion.

Important symbols/configuration:
- Include guard: `_dcn_3_5_0_OFFSET_HEADER`.
- `reg*` macros name directly addressed registers, usually paired with `reg*_BASE_IDX`.
- `ix*` macros name indexed/indirect register offsets used through index/data register windows.
- Address-block comments organize constants by hardware block, including Azalia/HDA audio controller, DCCG clock generation, DMU/DMCUB, MMHUBBUB, DCHUBBUB, perfmon, stream, endpoint, and input-endpoint blocks.
- Visible base index values include `1`, `2`, and `3`; consumers must use the matching base index with the offset.
- Several aliases intentionally share the same numeric address, such as `regGLOBAL_CAPABILITIES`, `regMINOR_VERSION`, and `regMAJOR_VERSION` all at `0x4b7000`, and immediate-command data/index registers sharing `0x4b7018`.

Dependencies and integration role:
- The file is self-contained but is meant to be included by AMD DRM/DC display code that performs MMIO or indexed register access.
- It likely pairs with separate mask/shift/value headers for bitfield-level access, though those are not visible here.
- The constants form a hardware/software ABI boundary: driver code depends on these exact offsets to program display clocks, audio endpoints, DMCUB mailboxes/scratch registers, interrupt destinations, power-gating controls, CRC/perf counters, memory windows, and writeback buffers.

Risks:
- Manual edits are high risk because a single wrong offset or `_BASE_IDX` can route register access to the wrong block.
- Repeated endpoint/stream/input-endpoint definitions are easy to desynchronize across instances.
- Shared-address aliases must not be deduplicated blindly; names represent different semantic fields or access interpretations.
- This is a partial chunk and ends mid-definition at `regDCHUBBUB_DCC_STAT2`, so completeness cannot be assessed from the prompt.

Study notes:
- Treat this as generated hardware map data rather than normal hand-authored C logic.
- Read by block: `az*` covers HDMI/DisplayPort audio codec/controller surfaces; `DCCG` covers clock/resync/DTO controls; `DMU`/`DMCUB` covers display microcontroller, interrupts, mailboxes, scratch, memory regions; `MMHUBBUB`/`DCHUBBUB` covers memory hub, VM, security, CRC, and request-path controls.
- When tracing usage, search for the exact macro name plus its `_BASE_IDX` pair.

### Chunk 2: `chunk-65ad40ba3eb7-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

Partial chunk of an AMD DCN 3.5 register-offset header. It is almost entirely C preprocessor data: `#define reg... 0x...` plus paired `#define reg..._BASE_IDX 2` constants. The visible content maps display hardware register names to numeric offsets for DC hub, VM, HUBP/HUBPREQ/HUBPRET, cursor, DPP, scaler, color, and perfmon blocks.

Purpose: provide compile-time register identifiers for low-level AMDGPU display code. These constants are hardware-interface data, not executable logic. They likely feed register access macros/tables elsewhere, where `regFOO` gives the register offset and `regFOO_BASE_IDX` selects a register base/index group. In this chunk every visible `_BASE_IDX` is `2`.

Important visible groups:
- `DCHUBBUB_*`: hubbub arbitration, QoS, DRAM state, self-refresh watermarks A-D, MALL, timeout, clock, soft reset, status, global timer, surface-check addresses, VTG controls, debug, and perfmon 6.
- `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`: repeated VM context control and page table base/start/end address registers, followed by default address and VM fault control/status/address registers.
- `HUBP0`-`HUBP3`: surface config, tiling, viewport, request size, hubp control/clock, VMPG/MALL config/status, debug, and per-HUBP perfmon blocks 7-10.
- `HUBPREQ0`-`HUBPREQ3`: pitch, VMID, primary/secondary surface and metadata addresses, flip control, in-use/earliest-in-use tracking, TTU/QoS controls, VM aperture/TLB controls, prefetch/vblank/flip/nominal timing parameters, cursor settings, p-state forcing, memory power, and status registers.
- `HUBPRET0`-`HUBPRET3`: read-line controls/status, interrupt, and memory power controls.
- `CURSOR0_0`-`CURSOR0_3`: cursor control, address, size, position, hot spot, stereo, memory power, and DMDATA registers.
- `DPP_TOP0`-`DPP_TOP2` visible partially: DPP control, soft reset, CRC, host read control.
- `CNVC_CFG0`-`CNVC_CFG2` visible partially: pixel format, format control, FP bias/scale, color keying, alpha LUT, pre-CSC matrices, degamma/realpha.
- `DSCL0`-`DSCL1`: scaler coefficient RAM, scale ratios/init, black color, update/autocal, overscan, blanking, recout/MPC size, line buffer, memory power, output buffer.
- `CM0`-`CM1`: post-CSC, gamut remap matrices, bias, gamma correction LUT and RAM A/B region/start/end/slope/offset controls, HDR multiplier, memory power, dealpha, debug.
- `DC_PERFMON6`-`DC_PERFMON12`: repeated perf counter control/state/current/hi/low registers.

Dependencies are only the C preprocessor and consumers that know these macro names. This chunk contains no includes, structs, functions, or conditionals. The address-block comments are the main organization metadata, with visible base-address annotations such as `0x0`, `0x370`, `0x6e0`, `0xa50`, and DPP/perfmon-specific bases.

Integration role: this is hardware ABI data for the AMD display driver. Any code that programs DCN 3.5 display hardware depends on these offsets matching the ASIC register map exactly. The repeated per-pipe/per-plane patterns let higher-level code address equivalent registers across HUBP/DPP instances by using instance-specific macro names.

Risks:
- Offsets are brittle hardware contracts; a single wrong hex value can make register programming target the wrong hardware field.
- The chunk begins mid-file, so include guards, generation provenance, and earlier register ranges are not visible.
- Repeated blocks are easy to edit incorrectly by hand; instance strides look regular in places but should not be assumed without the generator/source spec.
- `_BASE_IDX` being uniformly `2` is important visible configuration; changing it would affect how register base selection resolves.

Study notes: treat this file as generated register-map source. Read it by address block, not linearly. Notice naming structure: `reg<INSTANCE>_<BLOCK>_<REGISTER>` plus `BASE_IDX`. For compiler/tooling study, this is a good example of macro-heavy hardware-interface source where semantic meaning is encoded in identifiers and comments rather than types or functions.

### Chunk 3: `chunk-65ad40ba3eb7-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

This chunk is a generated-style AMD DCN 3.5 register offset header. It defines preprocessor macros mapping display hardware register names to MMIO register offsets, plus matching `*_BASE_IDX` macros. The visible region covers later DPP2 registers, DPP3 registers, OPP/FMT/DPG/CRC blocks, OPTC/OTG timing blocks, DIO/I2C/HPD/AUX blocks, and several DC perfmon blocks.

Important symbol patterns:

- `regCNVC_CFG2_*`, `regCNVC_CUR2_*`, `regDSCL2_*`, `regCM2_*`: DPP2 conversion, cursor, scaler, and color-management registers.
- `regDPP_TOP3_*`, `regCNVC_CFG3_*`, `regCNVC_CUR3_*`, `regDSCL3_*`, `regCM3_*`: corresponding DPP3 pipeline registers.
- `regFMT0_*` through `regFMT3_*`: output formatter clamp, dither, bit depth, stereo, 420/422 handling registers.
- `regDPG0_*` through `regDPG3_*`: display pattern generator controls, dimensions, colors, status.
- `regOPPBUF*`, `regOPP_PIPE*`, `regOPP_PIPE_CRC*`: OPP buffer, pipe control, and pipe CRC registers.
- `regODM0_*` through `regODM3_*`: OPTC input / ODM data-source, format, width, clock, memory configuration.
- `regOTG0_*` through `regOTG3_*`: timing-generator registers for totals, blanking, sync, counters, interrupts, CRC windows/data, global sync, DRR, DSC start, update status.
- `regDC_I2C_*`: DC I2C controller, DDC status/speed/setup, transactions, EDID detect, data.
- `regDIO_*`, `regHPD*_*`, `regDP_AUX*_*`: display I/O status/control, hotplug detect, and DisplayPort AUX channel registers.
- `regDC_PERFMON13_*`, `14`, `16`, `17`, `18`: perf counter/perfmon register groups.

Every visible `*_BASE_IDX` is `2`, which likely selects the same register base table/index for these display blocks in the generated AMD register-access layer. The address-block comments provide hardware block names and base addresses, but the usable C interface here is the macro set itself.

Dependencies are purely preprocessor-level: consumers include this header and use the `reg...` names in register tables or register-access macros elsewhere. This file does not include types, functions, structs, or inline logic in the visible chunk.

Integration role: this is ABI/binary-tooling-relevant hardware definition data. Driver code depends on these constants matching the ASIC register map exactly; mistakes here cause reads/writes to target the wrong display hardware registers. The repeated per-instance layout is important: many blocks are replicated with predictable suffixes (`0`-`4`, DPP2/DPP3, OTG0-OTG3), enabling table-driven display pipeline programming.

Risks and caveats:

- The chunk starts mid-definition with a bare `0x0fab`, so the preceding macro name is outside the provided view.
- There is no validation logic here; correctness depends on the generated register database/source.
- Offsets are dense but not always contiguous; consumers must use the named macros, not arithmetic assumptions.
- Some visible names preserve apparent hardware spelling, e.g. `DRR_CONTOL2`, so “fixing” names manually would likely break compatibility with generated tables or existing code.
- Since only offsets are present, field masks/shifts and semantics must come from companion headers or hardware docs not shown here.

Study notes: treat this header as data, not behavior. When tracing driver logic, search for these `reg...` symbols in register-list initializers and MMIO helper macros. The useful mental model is pipeline replication: DPP handles input processing/scaling/color conversion, OPP/FMT handles output formatting, OPTC/OTG handles timing, and DIO/I2C/HPD/AUX handles connector-side control and link services.

### Chunk 4: `chunk-65ad40ba3eb7-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

This chunk is a generated-style AMD DCN 3.5 register offset header. It defines preprocessor constants mapping display-controller register names to numeric MMIO/register offsets, plus paired `_BASE_IDX` constants. The visible portion covers display I/O blocks for AUX, VPG, AFMT, DME, DIG, DP, DCIO, GPIO/DDC/HPD, UNIPHY, and the beginning of PWRSEQ.

Important symbols are all `#define` register aliases, for example `regDIG0_HDMI_CONTROL`, `regDP0_DP_LINK_CNTL`, `regDCIO_CLOCK_CNTL`, `regDC_GPIO_HPD_MASK`, and `regDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*`. Each register has a companion `*_BASE_IDX`, consistently `2` in this chunk. Address-block comments group related registers and provide hardware block names and base addresses, such as `dce_dc_dio_dp0_dispdec`, `dce_dc_dcio_dcio_chip_dispdec`, and `dce_dc_dcio_dcio_uniphy*`.

The file has no functions, types, includes, or executable logic in this chunk. Its dependency surface is through macro consumers elsewhere in the AMD DRM display driver, likely register access helpers that combine these offsets with base-index metadata. The visible macro naming convention encodes instance number and subsystem: `DIG0..4`, `DP0..4`, `VPG0..4`, `AFMT0..4`, `DME0..4`, and `UNIPHY1..4`.

Integration role: this header is ABI/binary-tooling relevant because the numeric constants are hardware-facing register addresses. Driver code using these macros will read/write specific DCN 3.5 hardware registers for HDMI/DP link control, audio packets, infoframes, stream attributes, training patterns, MST/MSE state, DSC, ALPM, GPIO/DDC/HPD, and PHY control. The repeated per-instance blocks show predictable offset spacing across display pipes.

Risks are mostly data-correctness risks, not algorithmic ones. A wrong offset or wrong `_BASE_IDX` can silently program the wrong hardware register. Manual edits are high risk because the structure is repetitive and easy to misalign. The chunk starts mid-definition around `DP_AUX4` and ends with an incomplete `regPWRSEQ0_DC_GPIO_PWRSEQ_EN`, so this partial view is not enough to verify include guards, generation provenance, complete register coverage, or consumers.

Study notes: treat this as source-of-truth register metadata, not as logic. When reading driver code, map register access macros back to these names to understand which display pipe or PHY instance is being touched. Pay attention to instance suffixes and address-block comments; many names differ only by `0..4`, while the offsets shift by regular blocks.

### Chunk 5: `chunk-65ad40ba3eb7-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

Partial generated-style AMD DCN 3.5 register-offset header. This chunk contains only `#define` constants mapping symbolic register names to numeric offsets plus matching `*_BASE_IDX` selectors, with comments grouping constants by hardware `addressBlock` and base address.

Important visible register groups:

- `PWRSEQ0/1`: panel power sequencing, GPIO power-sequence controls, backlight PWM controls, delay/reference divider registers.
- `DSC_TOP0..3`, `DSCCIF0..3`, `DSCC0..3`: Display Stream Compression control, config/status, PPS config `0..22`, error metrics, rate buffer fullness, memory power, debug bus rotation.
- `DC_PERFMON19..22` and `DC_PERFMON3`: perf counter/perf monitor control, state, counter value low/high registers attached to DSC/writeback blocks.
- `DWB_*`: display writeback top and color-processing registers, including frame capture/window controls, CRC, overflow, soft reset, gamut remap matrices, OGAM LUT, RAMA/RAMB region programming.
- `DCHVM_*`: display virtual memory / RIOMMU-related controls and status.
- `DP_STREAM_ENC0..3`, `APG0..3`, `DME6..9`, `VPG6..9`, `DP_SYM32_ENC0..3`, `DP_DPHY_SYM320/321`, `DP_LINK_ENC0/1`: HPO DisplayPort stream/link/PHY/audio/video packet generator register offsets.
- `MPCC0..3`: MPC compositor plane-combine control registers such as top/bottom select, OPP ID, gains, background color, memory power, and status.
- `MPCC_OGAM0..3`: per-MPCC output gamma LUT, RAMA/RAMB region/slope/base/end/offset programming, and gamut remap matrices.
- `MPC_*`: MPC global configuration begins at the end of the chunk; `regMPC_CRC_RESULT_AR...` is cut off by the chunk boundary.

Configuration pattern: most display-core blocks in this chunk use `*_BASE_IDX 2`; MPC/MPCC blocks switch to `*_BASE_IDX 3`. Offsets are hexadecimal register indices, not typed variables or functions.

Dependencies are implicit: this header is meant to be included by AMDGPU/DCN register access code and paired with separate mask/shift headers or register-list macros. The constants likely feed macro-based MMIO accessors, so names and numeric values are ABI/binary-tooling relevant for hardware programming.

Integration role: this file is a low-level hardware map for DCN 3.5. Higher-level driver code should not derive these addresses itself; it should reference these symbolic names so per-ASIC register tables remain centralized.

Risks and notes:

- Manual edits are high risk: a wrong offset or base index can program unrelated display hardware.
- The chunk starts and ends mid-file, so surrounding include guards, generation metadata, and remaining MPC constants are not visible.
- `regAPG1_APG_PACKET_CONTROL` appears twice with the same value `0x3707`; identical macro redefinition is usually benign but suggests generated duplication worth preserving/validating against the source register database.
- Repeated blocks differ mainly by instance number and base address; compare instance deltas carefully when auditing generated output.
- Study this as a register map, not as executable logic: the meaningful structure is in block grouping, instance numbering, offset continuity/gaps, and `BASE_IDX` domains.

### Chunk 6: `chunk-65ad40ba3eb7-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

Partial view of an AMD DCN 3.5.0 ASIC register-offset header. The visible code is entirely preprocessor definitions: each `reg...` macro maps a hardware register name to a hexadecimal register offset, and each paired `reg..._BASE_IDX` macro selects the register base index used by the driver’s register access layer.

Important visible register groups include:

- MPC / output color processing: `regMPC_OUT{0..3}_MUX`, denorm controls/clamps, output CSC mode and coefficient registers.
- DC perf monitors: `regDC_PERFMON15_*`, `regDC_PERFMON23_*`.
- HPO HDMI path: AFMT5 audio packet/infoframe registers, VPG5 generic packet registers, DME5, HDMI link/FRL/stream/TB encoder registers.
- ABM backlight/content-adaptive brightness blocks: repeated `regABM{0..3}_*` definitions for PWM levels, ACE thresholds/slopes, luma stats, histogram bins/results, and master lock.
- MPCC MCM color-management blocks: repeated `regMPCC_MCM{0..3}_*` definitions for shaper LUTs, 3D LUTs, 1D LUTs, RAMA/RAMB regions, offsets, slopes, and memory power control.
- DLPC: `regDLPC_*` power/count/snapshot/resync controls.
- DPIA: `regDPIA_MU_*`, per-port clock/reset/status controls, interrupts, timeout/status, performance counters.
- HDA audio: `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regAZINPUTENDPOINT1_*`.
- DIO/DPIA and DIG stream mapping: `regDIO_DPIA_MUX{0..3}_DIO_DPIA_MUX_CONTROL`, `regDIG{0..4}_STREAM_MAPPER_CONTROL`.

Dependencies are implicit: there are no includes, functions, structs, or type definitions in this chunk. Consumers are expected to include this header and combine these offsets with register-field headers or register access macros elsewhere. The `addressBlock` comments and `base address` comments document hardware block provenance but do not themselves participate in compilation.

Integration role is ABI/binary-tooling-relevant: these constants define the MMIO/register address contract between the AMD DRM display driver and DCN 3.5.0 hardware. Small numeric mistakes can redirect reads/writes to the wrong hardware register.

Risks and notes:

- The chunk begins mid-definition before `regMPC_CRC_RESULT_AR_BASE_IDX`, so the immediately preceding symbol name is unavailable.
- Many blocks are repetitive instance expansions. Copy/paste or generator errors would be hard to spot manually.
- `_BASE_IDX` values vary by block: many display blocks use `3`, DLPC and DIO/DIG use `2`, HDA controller/endpoint use `0`, and `regAZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS_BASE_IDX` uses `1`.
- Some HDA aliases intentionally share the same offset, e.g. several `CORB_*` and immediate command/interface macros map to `0x0000`, `0x0001`, or `0x0006`; consumers must rely on field definitions or access width/context to distinguish them.
- The visible file ends with `#endif`, confirming this is the tail of a guarded header, but the guard name is not visible in this chunk.
