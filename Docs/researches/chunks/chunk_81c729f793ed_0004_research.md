# Chunk Research: chunk_81c729f793ed_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 7849-10426

## Scope

This chunk is a generated AMD DCN 3.0.1 register-offset header slice. It contains preprocessor constants for MMIO register offsets and matching `_BASE_IDX` selectors, not executable functions or data definitions. The visible range starts inside the `DIG0` block, covers most DIO/link-output related blocks for instances 0-3, then covers DCIO, DSC 0-2, DWB, DCHVM, MPCC 0-3, and the beginning of MPCC OGAM0.

The chunk defines 1205 register offset macros and 1205 base-index macros, though both ends are split by chunk boundaries. Most registers use `_BASE_IDX` value `2`; the MPC/MPCC register blocks in this range use `_BASE_IDX` value `3`.

## APIs And Macros Defined

- `mmDIG0_*` tail macros cover HDMI generic packet controls, HDMI audio clock regeneration/status, AFMT control, DIG back-end enable/control, TMDS control/pattern/balancer registers, DIG version, lane enable, and force-disable offsets.
- `mmDP0_*` through `mmDP3_*` define DisplayPort link offsets for link control, pixel format, MSA/colorimetry/timing/VBID, video stream control, DPHY training/scrambling/CRC/FEC-like test controls, secondary-data/audio packet controls, MSE/MST stream allocation and status, MSO/DSC controls, ALPM, GSP8-GSP11 controls, and generic-stream packet enable/status.
- `mmVPG1_*`, `mmVPG2_*`, and `mmVPG3_*` define video packet generator offsets for generic packet access/status/data, frame and immediate update controls, and MPEG info registers. `VPG0` is not in this chunk.
- `mmAFMT1_*`, `mmAFMT2_*`, and `mmAFMT3_*` define audio formatter offsets for VBI/audio/infoframe packet controls, IEC 60958 channel-status registers, audio CRC/status, audio source control, and memory power. `AFMT0` is not in this chunk.
- `mmDME1_*`, `mmDME2_*`, and `mmDME3_*` define DME control and memory-control offsets. `DME0` is only in the previous chunk.
- `mmDC_*`, `mmDCIO_*`, `mmUNIPHYA_*` through `mmUNIPHYD_*`, `mmPANEL_*`, `mmBL_*`, `mmPHY_AUX_CNTL`, and `mmAUXI2C_PAD_ALL_PWR_OK` define shared display I/O offsets for generic DC registers, clock/reference-clock control, UNIPHY link and channel crossbar control, write-command delay, pinstraps, panel power sequencing, backlight PWM, genlock/swaplock pads, soft reset, global sync, hot-plug detect, AUX/I2C pad control, PHY AUX control, and UNIPHY1-3 macro reserved control ranges.
- `mmDSC_TOP0_*` through `mmDSC_TOP2_*`, `mmDSCCIF0_*` through `mmDSCCIF2_*`, and `mmDSCC0_*` through `mmDSCC2_*` define Display Stream Compression top, CIF, core, PPS, status/error, rate-control, buffer, debug, and perfmon offsets for DSC instances 0-2.
- `mmDWB_*`, `mmFC_*`, and `mmDC_PERFMON20_*` define display writeback top, format-converter/source controls, writeback perfmon, DWB capture/line-buffer/scaler/gamut-remap, and DWB output gamma LUT/RAM A/RAM B offsets.
- `mmDCHVM_*` defines host-VM/display VM control, clock, memory, RIOMMU control, and RIOMMU status offsets.
- `mmMPCC0_*` through `mmMPCC3_*` define MPCC compositor controls for top/bottom selection, OPP routing, state machine, update lock, gains, background color, memory power, and status.
- The visible start of `mmMPCC_OGAM0_*` defines MPCC output-gamma control, LUT index/data/control, RAM A start/slope/base/end/offset, and RAM A region registers through `REGION_10_11`.

## Control Flow

There is no C runtime control flow in this range. The only "flow" is preprocessor symbol expansion by consumers. DCN 3.0.1 code includes this header, combines `mm..._BASE_IDX` with IP base macros, and stores absolute register addresses into per-block register tables.

The consumer pattern is visible in `dcn301_resource.c`: helpers such as `SR`, `SRI`, `SRII`, and related macros expand register names into `BASE(mm..._BASE_IDX) + mm...`. That means every register macro here has an implicit contract with its matching `_BASE_IDX` macro and with the `DCN_BASE__INST0_SEG...` base table. DMUB DCN 3.0.1 code also includes this header and uses `REG_OFFSET`-style expansion for common DMUB-accessed registers.

The register blocks are ordered as generated address blocks. Instance repetition is regular: DIG/DP instances advance by `0x100` offset steps for visible DIO link instances, VPG/AFMT/DME instance blocks are aligned with DIG instances, DSC instances advance from `0x3000` to `0x3170` to `0x32e0`-style block offsets for the visible top/core/perfmon groups, and MPCC instances use base-index segment `3` with compact offsets `0x0000`, `0x0020`, `0x0040`, and `0x0060`.

## State And Data Effects

This header does not allocate storage or mutate state by itself. Its values describe hardware state surfaces:

- DIO stream encoder and DP link registers control live display-output behavior, including link training, stream format, MSA metadata, secondary-data packets, audio timing packets, DSC-over-DP, ALPM, and packet update status.
- AFMT, VPG, and DME registers expose packet/audio formatting state associated with stream encoders.
- DCIO and UNIPHY registers expose physical display I/O routing, resets, clocks, hot-plug detect, AUX/I2C pads, panel power sequencing, and backlight PWM state.
- DSC registers expose compression programming, PPS configuration, rate-control state, error/status counters, and perfmon counters for three DSC engines.
- DWB registers expose writeback enable, source, capture, scaler, gamut, gamma LUT, and perfmon state.
- DCHVM registers expose display VM/RIOMMU state used by display memory access.
- MPCC registers expose compositor routing/blending/update-lock state. The MPCC OGAM0 subset exposes output-gamma LUT/RAM state for MPCC output processing, but the chunk ends before the block is complete.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` includes this offset header together with `dcn_3_0_1_sh_mask.h`, `vangogh_ip_offset.h`, and other IP headers. Its register-list macros depend on these names compiling exactly.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes this header for DMUB register offset tables.
- Field masks and shifts for these offsets are in the paired `dcn_3_0_1_sh_mask.h`; this chunk only supplies addresses.
- Address-block comments and `_BASE_IDX` values depend on generated IP base definitions such as `DCN_BASE__INST0_SEG2` and `DCN_BASE__INST0_SEG3`, supplied outside this header by DCN/IP offset infrastructure.
- Higher-level users are the DC display modules for stream encoders, link encoders, VPG, AFMT, DSC, DWB, MPCC, panel control, AUX/I2C, and DMUB register access. Those modules use local register-list macros that refer to selected symbols from this generated namespace.

## Risks And Invariants

- The range is not standalone. It starts at `mmDIG0_HDMI_GC_BASE_IDX` without the matching `mmDIG0_HDMI_GC` offset macro, and it ends at `mmMPCC_OGAM0_MPCC_OGAM_RAMA_REGION_10_11` without the matching `_BASE_IDX` line.
- Offset and base-index pairs are an invariant. A consumer expanding `BASE(mmX_BASE_IDX) + mmX` will fail to compile if either macro is missing, or will access the wrong MMIO address if a value is changed incorrectly.
- The `_BASE_IDX` split between `2` and `3` is significant. Accidentally moving MPCC/OGAM registers to segment `2`, or DIO/DCIO/DSC/DWB/DCHVM registers to segment `3`, would silently calculate wrong register addresses.
- The chunk contains many repeated per-instance blocks. Copy/paste or generation drift in a single instance can affect only one display pipe/link, making failures hardware- and connector-dependent.
- Reserved UNIPHY macro ranges are still part of the register ABI. Removing or renaming `RESERVED*` macros may break generated tables or downstream code even if the semantic field names are unknown.
- DSC, DWB OGAM, and MPCC OGAM programming uses grouped RAM/region registers where order and pairing matter. Missing a region/base-index line can corrupt LUT programming or make register-list macro expansion incomplete.
- Because this is generated hardware register data, there is little local type checking beyond macro existence. Semantic correctness depends on ASIC documentation and matching the paired `sh_mask` header.

## Unresolved Cross-Chunk References

- The beginning of the `DIG0` block, including `mmDIG0_HDMI_GC`, `DIG0` front-end registers, `VPG0`, `AFMT0`, and `DME0`, is before this chunk.
- The rest of `MPCC_OGAM0`, starting with `mmMPCC_OGAM0_MPCC_OGAM_RAMA_REGION_10_11_BASE_IDX`, continues after this chunk.
- The paired masks and shifts for all visible registers are outside this file slice in `dcn_3_0_1_sh_mask.h`.
- The definitions of `DCN_BASE__INST0_SEG2`, `DCN_BASE__INST0_SEG3`, `BASE(...)`, `REG_OFFSET`, `SRI`, `SRII`, and related register-list expansion helpers are outside this chunk.
- Runtime behavior for programming these registers is in downstream DC/DMUB modules, including DIO stream/link encoder, VPG, AFMT, DSC, DWB, MPCC, panel, AUX/I2C, and resource construction code.
