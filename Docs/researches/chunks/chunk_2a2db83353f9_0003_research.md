# Chunk Research: chunk_2a2db83353f9_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`  
Line range: 5263-7905

## Scope And Role

This chunk is part of a generated AMD DCN 3.0.3 register offset header. It exports preprocessor constants for memory-mapped (`mm*`) and indirect-indexed (`ix*`) hardware register addresses plus matching `*_BASE_IDX` constants where the register belongs to a memory-mapped base-index aperture. There are no C functions, structs, runtime branches, or mutable variables in this range; its "API" is the macro namespace consumed by AMDGPU display driver code and by paired shift/mask headers.

The visible range starts in the middle of the `DIG1` HDMI/DVI/TMDS encoder register group, then defines the complete `DP1` DisplayPort encoder block, DCIO global/chip GPIO and panel-control registers, DSC0/DSC1 compression blocks and perf counters, DWB writeback blocks, MPC/MPCC/OGAM/compositor blocks, HPO HDMI stream-encoder blocks, ABM0/ABM1 adaptive backlight blocks, HDA controller registers, VGA indirect indexes, Azalia codec/descriptor/sink/CRC/stream indirect tables, and endpoint0-endpoint2 plus the first part of endpoint3 Azalia F0 codec endpoint tables.

## APIs And Exported Macros

- `mmDIG1_*` tail macros expose the end of the DIG1 audio formatter/backend/TMDS/lane-disable register sequence. The chunk begins at `mmDIG1_AFMT_CNTL_BASE_IDX`, so the matching `mmDIG1_AFMT_CNTL` value is just before this range.
- `mmDP1_DP_*` macros cover the DP1 register set for link control, pixel format, MSA colorimetry/timing, video stream control, DPHY training/pattern/CRC/scrambling, secondary data packets, audio M/N timestamps, MST/MSE scheduling, MSO, DSC attachment, generic secondary packets, and DB status. Each visible DP1 `mm` register uses base index `2`.
- `mmDC*`, `mmDCIO*`, `mmUNIPHYA*`, `mmUNIPHYB*`, `mmLVTMA*`, `mmBL*`, and `mmPHY_AUX_CNTL` provide DCIO display-clock, reference-clock, PHY link/channel crossbar, panel power sequencing, backlight PWM, genlock/swaplock pads, soft reset, GPIO/DDC/HPD/power-sequence pad, TX/RX/pull-up, and AUX-control offsets.
- `mmDSC*`, `mmDSCCIF*`, and `mmDSCC0_*` / `mmDSCC1_*` define display stream compressor top, CIF, DSCC, RC model, picture-parameter, debug, slice, memory, and perf-monitor registers for DSC0 and DSC1. DSC0 mostly uses base index `2`; DSC1 and later blocks use base index `3`.
- `mmDWB*` and `mmDC_PERFMON12_*` expose display writeback top, scaler/capture/control, warmup, debug/status, line-buffer, and writeback perf-counter registers.
- `mmMPCC0_*`, `mmMPCC1_*`, `mmMPCC_*`, and `mmMPC_*` define MPC compositor mux, alpha/blend, background, top gain, OGAM RAM/control, mux/status, output CSC, readback/mem power, RMU, and perf-monitor offsets.
- `mmAFMT2_*`, `mmVPG2_*`, `mmDME2_*`, `mmHPO_TOP_CLOCK_CONTROL`, and `mmDC_PERFMON16_*` cover HPO HDMI stream encoder 0 audio formatter, video packet generator, data-mapping engine, HPO top clock, and HPO perf counters.
- `mmABM0_*` and `mmABM1_*` expose adaptive backlight management blocks, including histogram control/readouts, current and target backlight levels, inserted-frame timing, algorithm state, debug, and backlight master-lock registers.
- `mmCORB*`, `mmRIRB*`, `mmIMMEDIATE*`, `mmDMA_POSITION*`, `mmWALL_CLOCK_COUNTER_ALIAS`, and `mmAZENDPOINT_IMMEDIATE_*` expose HDA/Azalia controller and endpoint command/response ring or immediate-command aliases.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, and `ixATTR*` define VGA sequencer, CRT controller, graphics, and attribute indirect indexes.
- `ixAZALIA_F2_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0CONTROLLER_*`, `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*`, and `ixAZF0ENDPOINT[0-3]_*` define Azalia codec, audio descriptor, sink info, CRC result, per-stream latency/FIFO, and per-endpoint F0 codec control indexes.

## Control Flow And Data Model

The header has no executable control flow. Consumers include this file and use macro expansion to turn symbolic register names into numeric offsets for low-level register access helpers. For `mm*` entries, the effective register selection is typically the pair of `mmNAME` and `mmNAME_BASE_IDX`; the value is the register offset while the base index selects the register aperture or address-space table known to the AMDGPU register-access layer.

The generated file is organized by `// addressBlock:` and `// base address:` comments. Within each block, registers are emitted as adjacent `#define` pairs for memory-mapped offsets, or as single `ix*` indirect-index constants. The visible block order is significant for maintainers because adjacent instances share repeated layout patterns: DSC0/DSC1, MPCC0/MPCC1, OGAM0/OGAM1, ABM0/ABM1, sixteen Azalia stream tables, and repeated Azalia endpoint tables.

## State And Invariants

- No runtime state is stored in this chunk. The only state-like information is encoded in immutable macro constants.
- Every complete memory-mapped register in this range should have a matching `*_BASE_IDX` line. The chunk starts with an orphaned `mmDIG1_AFMT_CNTL_BASE_IDX` because the corresponding offset macro is in the previous chunk.
- Indirect `ix*` registers intentionally do not have `*_BASE_IDX` companions. Their numeric values are indexes into an indirect register file rather than direct MMIO offsets.
- Repeated hardware instances preserve consistent relative layouts: DSC0/DSC1 share DSCC/DSCCIF register names with instance numbers and different base offsets; MPCC and OGAM instances similarly repeat with shifted base addresses; Azalia endpoints reuse identical F0 codec index sequences.
- Several HDA controller macros intentionally alias the same numeric offset with different semantic names, such as CORB control/status/size at `0x0001` and RIRB control/status/size at `0x0005`. This reflects indexed bitfield views, not duplicate C definitions.
- Base indexes change across hardware domains: early DIG1/DP1/DCIO/DSC0 entries use base index `2`, many DSC1/DWB/MPC/HPO/ABM display blocks use base index `3`, HDA controller registers use base index `0` or `1`, and indirect `ix*` tables have no base index.

## Dependencies

- Consumers depend on the AMDGPU/DC display register-access helpers that accept `mm*` offset and `*_BASE_IDX` macro pairs.
- Correct bit interpretation depends on the paired shift/mask header for this ASIC generation, especially `dcn_3_0_3_sh_mask.h`.
- The register names mirror hardware address-block metadata for DCN 3.0.3 display IP. Any regeneration must remain synchronized with ASIC register databases and with neighboring DCN offset headers.
- Functional users are outside this header, in DRM/AMDGPU display code configuring DIO/DP/HDMI, DCIO GPIO and PHY routing, DSC, DWB, MPC composition, HPO, ABM, HDA audio, VGA compatibility, and Azalia codec endpoints.

## Risks And Edge Cases

- The chunk boundary at line 5263 splits the `mmDIG1_AFMT_CNTL` pair. A chunk-local parser could incorrectly report a missing offset unless it consults the previous lines.
- The range ends at `ixAZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR4`; the rest of endpoint3 and later endpoints are outside this chunk. Endpoint3 must not be treated as complete from this report alone.
- Because this is generated hardware data, a single incorrect hex value or base index can cause register writes to target the wrong display block. There is no type checking beyond macro names.
- Aliased offsets in the HDA controller block are expected but can look like duplicate-register mistakes to generic duplicate-value linters.
- `mm` and `ix` names follow different access paths. Accidentally using an `ix*` index with MMIO helpers, or ignoring a `*_BASE_IDX` for an `mm*` register, would produce incorrect hardware access.
- Repeated instance layouts invite copy/paste or generation drift. The DSCC0/DSCC1, MPCC0/MPCC1, ABM0/ABM1, stream0-stream15, and endpoint tables should be compared against neighboring instances when validating changes.
- The numeric constants are ASIC-specific. Reusing these macros for other DCN revisions without checking the matching offset header risks silent register-map mismatches.

## Unresolved Cross-Chunk References

- Earlier chunks contain the include guard start, file-level comments, prior address blocks, and the beginning of the DIG1 block including `mmDIG1_AFMT_CNTL`.
- Later lines complete `azf0endpoint3_endpointind`, define endpoint4-endpoint7, define input endpoint0-input endpoint7 tables, and close the include guard.
- Bitfield masks, shifts, and semantic meaning for each register are not in this offset header; they must be resolved from the companion `dcn_3_0_3_sh_mask.h` and from driver code that uses these macros.
- The runtime access patterns, ordering constraints, polling requirements, and hardware programming sequences are not visible here. They are owned by AMDGPU display implementation files that include this generated header.
- This is only a chunk report. It does not merge adjacent chunk reports and does not mark any checklist item complete.
