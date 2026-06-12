# Chunk Research: chunk_ace0299f1b0e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 1-2552

## Overview

This chunk is the opening slice of a generated AMD DCN 2.0.1 ASIC register shift/mask header. It contains the file license, include guard, address-block comments, register comments, and preprocessor constants that describe bit positions and bit masks for hardware register fields. There are no C functions, structs, or runtime statements in this range; the exported API is the macro namespace consumed by AMD display driver register helper code.

Within lines 1-2552 the chunk defines 2,092 preprocessor constants: the header guard plus 1,051 `__SHIFT` constants and 1,040 `_MASK` constants across 387 register names. The range starts at the top of the file and ends in the middle of the `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` register field definitions, so some masks for that register fall in the next chunk.

## APIs

- `_dcn_2_0_1_SH_MASK_HEADER` is the include guard for the full generated header.
- Every hardware field is exported as a pair of macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The shift macro gives the least-significant bit index of the field, and the mask macro gives the already-positioned 32-bit mask with an `L` suffix.
- The macro pairs are designed for register helper call sites such as `FD(reg_field)`, which expands to `reg_field ## __SHIFT, reg_field ## _MASK`, and for local `FN(reg_name, field_name)` patterns that copy field shifts and masks into per-block register metadata structures.
- Address-block comments group the constants by display hardware block. This chunk covers the beginning of DCN 2.0.1 display clock/audio/hubbub/hubp state:
  - `dce_dc_dccg_dccg_dispdec`: display clock generation, DTO, gate-disable, perfmon, pixel-rate, audio DTO, and vsync counter fields.
  - `dce_dc_dccg_dccg_dfs_dispdec`: dentist display-clock divider/change status, display interrupt status, and AZ clock control.
  - `dce_dc_hda_*`: Azalia endpoint/controller/root/input endpoint register fields for audio codec access, DMA behavior, power state, stream format capability, and connectivity.
  - `dce_dc_dchubbub_*`: hubbub SDPIF, return-path DCC constants, arbitration watermarks, timeout/status, soft reset, clocks, VTG controls, and surface checker fields.
  - `dce_dc_dcbubp0_*`: HUBP0, HUBPREQ0, HUBPRET0, and cursor0 field definitions for surface setup, viewport dimensions, flip control, TTU/QoS timing, memory power control, read-line interrupts, and cursor metadata.
  - `dce_dc_dcbubp1_*`: matching HUBP1/HUBPREQ1/HUBPRET1/cursor0 field definitions, with some added HUBP measurement-window fields.
  - The range begins `dce_dc_dcbubp2_dispdec_hubp_dispdec` and includes the first HUBP2 surface/viewport/request-size fields.
- Representative register APIs in this chunk include `DCCG_GATE_DISABLE_CNTL__*`, `OTG0_PIXEL_RATE_CNTL__*`, `DENTIST_DISPCLK_CNTL__*`, `DISP_INTERRUPT_STATUS__*`, `DCHUBBUB_ARB_*`, `HUBP0_DCHUBP_CNTL__*`, `HUBPREQ0_DCSURF_SURFACE_CONTROL__*`, `HUBPRET0_HUBPRET_INTERRUPT__*`, and `CURSOR0_0_CURSOR_CONTROL__*`.

## Control Flow

There is no executable control flow in this chunk. Compile-time flow is purely preprocessor substitution: driver sources include this header, pass field names through helper macros, and the compiler receives numeric shift/mask constants.

The effective data flow is:

1. DCN 2.0.1 driver sources include `dcn_2_0_1_offset.h` for register addresses and this `dcn_2_0_1_sh_mask.h` file for bit layouts.
2. Register-list macros in DCN block implementations select field names.
3. Helper macros such as `FD(...)` or block-local `FN(...)` concatenate token names to retrieve the `__SHIFT` and `_MASK` constants from this header.
4. Generic register helpers use the shift and mask values to update, set, poll, or decode hardware register fields.

The comment order is significant for human maintenance but has no semantic effect on the compiler. Registers for repeated instances follow a generated pattern: HUBP0/HUBPREQ0/HUBPRET0/cursor0 are followed by the analogous HUBP1/HUBPREQ1/HUBPRET1/cursor0 definitions, then HUBP2 begins near the end of this range.

## State

- This chunk does not allocate storage or maintain software state.
- It encodes hardware state layout as constants: clock gates, DTO phase/modulo values, interrupt status/clear/mask bits, power state bits, display surface addresses, DCC/TMZ flags, viewport coordinates, flip pending/status bits, QoS and TTU timing fields, watermarks, and cursor metadata fields.
- All visible masks are 32-bit register masks. Several full-register fields use `0xFFFFFFFFL`; high-address fields commonly use `0x0000FFFFL`; status/control bits often use single-bit masks such as `0x00000001L` or high-bit masks such as `0x80000000L`.
- Some field names deliberately encode status-clear aliases at the same shift/mask as status bits, for example interrupt or clear fields that share bit positions. Consumers must preserve the intended write-one-to-clear or status-read behavior from the hardware spec; this header only provides bit locations.
- The chunk boundary leaves `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` partially visible: shifts and the first five masks are included through `META_CHUNK_SIZE_C_MASK`, while the remaining masks appear after line 2552.

## Dependencies

- This header depends on consumers including the matching DCN 2.0.1 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`, when they need register addresses as well as field layouts.
- Known direct consumers include DCN 2.0.1 display files such as `dcn201_clk_mgr.c`, `dcn201_resource.c`, and `irq_service_dcn201.c`, which include both the offset header and this shift/mask header.
- Runtime register access depends on AMD display helper APIs in files such as `dm_services.h` and `reg_helper.h`; for example `FD(reg_field)` assumes every referenced field has exactly the generated `__SHIFT` and `_MASK` names.
- The values are generated from AMD ASIC register descriptions. Correctness depends on this generated file staying synchronized with hardware, the paired offset header, and the higher-level DCN 2.0.1 block-specific register lists.
- The repeated instance naming scheme depends on stable register prefixes (`HUBP0`, `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, `HUBP1`, `CURSOR0_1`, etc.) matching the names used by block constructors and field-list macros elsewhere in the display driver.

## Risks

- The file is generated-style hardware contract data. Manual edits to a shift or mask can silently corrupt MMIO writes, status polling, interrupt handling, power gating, surface programming, or cursor programming without producing a compile error.
- Token-concatenating helper macros are brittle: a renamed field, missing `_MASK`, missing `__SHIFT`, or instance prefix mismatch becomes a build failure only where that exact field is referenced.
- Numeric masks include many status, interrupt-clear, and mask-control fields with overlapping shifts. Treating identical bit positions as duplicates rather than distinct hardware semantics could break clear/status/mask operations.
- The line range ends mid-register. Any per-chunk analysis that assumes all visible registers are complete would be wrong for `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C`.
- The header exposes constants but no access policy. The same field constants may be used in contexts with different sequencing requirements, such as clock enable/gate changes, underflow clears, flip-control updates, or memory power transitions.
- Because many blocks are repeated with only an instance number changed, copy/paste or generator drift can create subtle per-instance mismatches that look visually correct. Cross-checking against the offset header and generated source of truth is necessary before modifying values.
- Several masks use the sign bit (`0x80000000L`) or full width (`0xFFFFFFFFL`) with a signed long suffix on some architectures. Existing kernel code expects these macros, but new code should keep types explicit when mixing with narrower or signed temporaries.

## Unresolved Cross-Chunk References

- The full header continues after line 2552 with the rest of `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C`, `HUBP2_DCHUBP_CNTL`, later HUBP2/HUBPREQ2/HUBPRET2/cursor blocks, and additional DCN 2.0.1 register fields.
- The paired offset constants are not in this chunk; register addresses and base-index mappings must be read from `dcn_2_0_1_offset.h`.
- Higher-level block register lists and field-list structures that reference these macros are outside this source file, primarily in the DCN 2.0.1 display implementation under `sources/linux/drivers/gpu/drm/amd/display/dc/`.
- Hardware semantics for each field, including legal values, write ordering, read/clear behavior, and power/clock sequencing, are not represented here and must be inferred from DCN driver code or AMD register specifications.
