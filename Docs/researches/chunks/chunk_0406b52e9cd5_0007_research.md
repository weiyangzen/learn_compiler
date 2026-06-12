# Chunk Research: chunk_0406b52e9cd5_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 14833-17357

## Scope

This chunk is a generated AMD DCN 2.0 register shift/mask header slice. It defines C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) for the `HUBP5` pipeline tail, `HUBPREQ5`, `HUBPRET5`, `CURSOR0_5`, `DC_PERFMON12`, `HUBPXFC5`, and the beginning of DPP0 blocks (`DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`).

The chunk starts mid-register: lines 14833-14845 contain only the final masks for `HUBP5_DCHUBP_CNTL`; the corresponding register comment and shifts are in the previous chunk. It ends mid-register-family at `CM0_CM_SHAPER_RAMB_REGION_12_13`, with later masks and later RAMB region registers expected in the next chunk.

## APIs and Data Surface

This file exposes no functions or runtime APIs. Its public interface is macro names consumed by AMD display driver register-access helpers. The naming convention is consistent:

- `<block>_<register>__<field>__SHIFT` gives the right-shift amount for a field within a 32-bit MMIO register.
- `<block>_<register>__<field>_MASK` gives the unshifted field mask, usually with an `L` suffix.
- Register group comments (`//HUBPREQ5_DCSURF_FLIP_CONTROL`, etc.) act as generated section labels, not compiled symbols.
- `// addressBlock:` comments identify the hardware address block represented by the following register-field macros.

Major exposed macro groups in this slice:

- `HUBP5`: clock gating/enables, virtual memory page config, request debug, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ5`: surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, surface control, flips, queue/pacing, in-use addresses, TTU/QoS, VM aperture/page-table/fault settings, display timing/prefetch parameters, cursor timing, and request-memory power control/status.
- `HUBPRET5`: DET buffer/crossbar controls, DET/DMROB/PIXCDC memory power controls, read-line windows/status, and interrupt masks/status/clears.
- `CURSOR0_5`: cursor enable/mode/address/size/position/hotspot/stereo, cursor memory power, and display metadata (`DMDATA`) address/control/QoS/status/software data fields.
- `DC_PERFMON12`: performance counter control/state, perfmon control, counter interrupt status/ack bits, and high/low counter-value reads.
- `HUBPXFC5`: crossbar/frame-composition control, XBUF read base addresses and pitch, delay/prefetch/underflow controls, slave VTG/scaler timing, and MPC destination start.
- `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`: DPP clock/reset/CRC/host-read controls; color conversion/format/keyer/cursor controls; scaler coefficient, ratio, init, recout, line-buffer, output-buffer and memory-power controls; color-management matrices, gamut remap, bias, degamma, blend gamma, HDR multiplier, shaper LUTs and region tables.

## Control Flow

There is no executable control flow in this chunk. All lines are preprocessor definitions or generated comments. Runtime behavior is introduced only when other C source files include this header and use the macros to compose, read, or update MMIO register fields.

The implied use pattern in the driver is:

1. Select a register address macro from a companion register-address header.
2. Use this header's `__SHIFT` and `_MASK` constants to pack or extract a field.
3. Read/write the hardware register through AMD display register helper macros.

## State and Hardware Meaning

The macros describe hardware-visible state, not software storage. Notable state clusters visible in this chunk include:

- Display pipe and fetch control state: `HUBP5_DCHUBP_CNTL` flags for blanking, disable, outstanding requests, timeout, and underflow are partially visible at the chunk start.
- Surface fetch state: `HUBPREQ5_DCSURF_*` defines pitch, base addresses, metadata addresses, DCC/TMZ flags, flip pending state, triple-buffering/GSL flags, queue IDs, and in-use addresses for primary/secondary and luma/chroma surfaces.
- Memory management state: `HUBPREQ5_DC_VM_*` and `HUBPREQ5_DCN_VM_MX_L1_TLB_CNTL` define VMID, system aperture defaults, page-table base/start/end, protection fault addresses/defaults, fault interrupt/default handling, L1 TLB enable, and unmapped access behavior.
- Timing and QoS state: `HUBPREQ5_DCN_*_TTU_*`, `BLANK_OFFSET`, `DST_*`, `PREFETCH_SETTINGS`, `VBLANK_PARAMETERS_*`, `FLIP_PARAMETERS_*`, `NOM_PARAMETERS_*`, and per-line delivery fields encode request delivery, prefetch, and vertical blank/flip timing.
- Cursor and metadata state: `CURSOR0_5_CURSOR_*` and `CURSOR0_5_DMDATA_*` define cursor image placement, memory attributes, stereo offset, metadata transport, QoS, and software-injected metadata words.
- Performance monitor state: `DC_PERFMON12_*` fields define counter state selection, threshold/control behavior, interrupt ack/status bits, and counter-value reads.
- DPP/color/scaler state: `DPP_TOP0_*`, `CNVC_*`, `DSCL0_*`, and `CM0_*` define pixel conversion, scaler coefficient RAM access, scaling ratios, recout/MPC geometry, memory power state, color-space conversion matrices, gamut remap matrices, LUT index/data/write enables, and piecewise region descriptors for degamma, blend gamma, and shaper RAMs.

Several field names imply write-one-to-clear or status/ack behavior (`*_CLEAR`, `*_CLR`, `*_ACK`, `*_STATUS`), but this chunk only supplies bit encodings. Correct side effects depend on register documentation and calling code.

## Dependencies

This chunk depends on surrounding generated register headers for full use:

- Companion address headers must define the actual MMIO register offsets for these named registers.
- Earlier/later parts of `dcn_2_0_0_sh_mask.h` define adjacent instances and fields not contained in this range.
- AMD display helper macros/functions must consume these constants to perform masked register operations.
- Hardware documentation or generated source metadata is required to interpret enum values for multi-bit fields such as pixel formats, cursor modes, QoS levels, memory power states, LUT modes, perfmon selections, and scaler filter types.

The prefix numbering indicates this is instance-specific metadata (`HUBP5`, `HUBPREQ5`, `HUBPRET5`, `CURSOR0_5`, `DPP_TOP0`, `CM0`), so equivalent fields for other pipes likely live in other chunks with different numeric prefixes.

## Risks and Gotchas

- The line range cuts through register definitions at both ends. Consumers of this report must merge with adjacent chunks to avoid treating `HUBP5_DCHUBP_CNTL` or `CM0_CM_SHAPER_RAMB_REGION_12_13` as complete based on this chunk alone.
- Many fields share names with suffixes `_C`, `_B`, `_G`, `_R`, `_L`, and numeric surface/cursor indices. Confusing luma/chroma or color-channel variants could program the wrong register bits even though masks look structurally similar.
- `MASK_MASK` macro names such as `SURFACE_GSL_MASK_MASK` and `DPP_CRC_MASK_MASK` are generated from field names ending in `MASK`; they are intentional but easy to mishandle in scripts that strip suffixes naively.
- Several 32-bit masks are full-width (`0xFFFFFFFFL`) or high-bit masks (`0x80000000L`). Code using signed `long` assumptions or non-32-bit intermediate types can produce misleading values on some build targets.
- Status/clear/ack fields are mixed in the same registers as enable/type fields for flip interrupts, HUBPRET interrupts, XFC underflow, and perfmon counters. Read-modify-write helpers must preserve unrelated bits and respect hardware clear semantics.
- Large repeated LUT region tables for `CM0_CM_DGAM_*`, `CM0_CM_BLNDGAM_*`, and `CM0_CM_SHAPER_*` have regular pair packing: region N fields generally use low bits and region N+1 fields use upper bits. Off-by-one region indexing would silently write a valid but wrong field.

## Unresolved Cross-Chunk References

- `HUBP5_DCHUBP_CNTL` is incomplete in this chunk. Its comment and `__SHIFT` definitions occur before line 14833; this chunk only includes masks from `HUBP_IN_BLANK_MASK` through `HUBP_UNDERFLOW_CLEAR_MASK`.
- The earlier `HUBPREQ5_DCSURF_*` address and pitch section begins at line 14898, but equivalent address offset macros are outside this file or earlier companion files.
- `CM0_CM_SHAPER_RAMB_REGION_12_13` is incomplete at the end of the chunk. Lines after 17357 should contain its remaining masks and subsequent `CM0_CM_SHAPER_RAMB_REGION_*` definitions.
- The semantic enum values for fields such as `CURSOR_MODE`, `SURFACE_FLIP_TYPE`, `PAGE_TABLE_DEPTH`, `SCL_COEF_RAM_FILTER_TYPE`, `CM_DGAM_LUT_MODE`, and memory power states are not visible in this chunk.
- Other pipe instances (`HUBP0-4`, `HUBP6+`, `DPP_TOP1+`, `CM1+`, etc.) are outside this chunk and must be checked for duplicated or instance-specific differences.
