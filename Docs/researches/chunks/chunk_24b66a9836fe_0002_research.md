# Chunk Research: chunk_24b66a9836fe_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 2512-4963

## Scope And Role

This chunk is a generated-style register bitfield header slice for AMD DCE 12.0 display hardware. It contains 2,169 `#define` macros, almost all arranged as paired `__SHIFT` and `_MASK` constants under `//REGISTER_NAME` comments. Driver code includes this header to build read/modify/write values for memory-mapped display controller registers without hardcoding bit positions.

The visible range starts in the middle of the `DCE_VERSION` register group, containing only the `MAJOR_VERSION_MASK` and `MINOR_VERSION_MASK` macros; its matching shift macros are immediately before the chunk. The range ends in the middle of `DMCU_INTERRUPT_TO_UC_EN_MASK`, after the first set of `*_SHIFT` definitions and before the corresponding masks for those fields.

## APIs

The API surface is preprocessor-only. There are no C functions, structs, enums, inline helpers, storage definitions, or executable statements in this range. The exported names follow the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a field inside a 32-bit register.
- `REGISTER__FIELD_MASK`: mask for the same field, usually with an `L` suffix.

The macro groups visible here cover these main hardware blocks:

- DCCG and clocking: `PHYPLLG_PIXCLK_RESYNC_CNTL`, `DCCG_GTC_*`, `DENTIST_DISPCLK_CNTL`, `MIPI_DTO_*`, `DAC_CLK_ENABLE`, `DVO_CLK_ENABLE`, `DISPCLK_FREQ_CHANGE_CNTL`, `DCCG_PERFMON_CNTL`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`, `PIXCLK*_RESYNC_CNTL`, `CRTC*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE/MODULO`, `DCCG_SOFT_RESET`, `SYMCLK*`, `DVOACLK*`, and audio DTO/test-clock selection registers.
- Frame buffer compression: `FBC_CNTL`, `FBC_IDLE_FORCE_CLEAR_MASK`, `FBC_START_STOP_DELAY`, `FBC_COMP_CNTL`, `FBC_COMP_MODE`, `FBC_IND_LUT0` through `FBC_IND_LUT15`, CSM/client region masks, debug/status, alpha controls, and related miscellaneous controls.
- Power gating and DCPG: `PIPE0` through `PIPE5` power-gate config/enable/status groups, `DSI_PG_*`, `DCFEV0/1_PG_*`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_CONTROL`, and `DCPG_INTERRUPT_CONTROL2`.
- DMIF, MCIF, DCI, and DCHUB: `DMIFV_STATUS`, `DMIF_CONTROL`, `DMIF_STATUS`, pipe arbitration/max-request controls, `DMIF_P_VMID`, address calculation/status controls, `LOW_POWER_TILING_CONTROL`, `MCIF_*`, `SMU_WM_CONTROL`, `RBBMIF_*`, `DCI_MEM_PWR_*`, `DCI_CLK_CNTL*`, `PIPE*_DMIF_BUFFER_CONTROL`, `DMIF_URG_OVERRIDE`, DVMM/PTE/fault controls, framebuffer and AGP/DRAM aperture controls, and `DCHUB_CONTROL_STATUS`.
- Writeback and conversion/scaler: `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, window/source-size/update controls, color-space conversion matrix/round/clamp registers, CNV test CRC/input selection, `WB_SOFT_RESET`, warm-up controls, WBSCL coefficient RAM, mode/tap/destination/filter/clamp/overflow/conflict/outside-pixel/backpressure/RAM-shutdown controls.
- DMCU and interrupt routing: `DMCU_CTRL`, `DMCU_STATUS`, firmware address and checksum registers, RAM access and ERAM/IRAM read/write controls, event trigger, microcontroller internal interrupt status, static-screen interrupt status, DMCU interrupt status, host enable mask, and the beginning of microcontroller enable mask definitions.

## Control Flow

There is no runtime control flow in the chunk. The ordering is declarative:

1. A `//REGISTER_NAME` comment introduces a group.
2. One or more `__SHIFT` macros assign field bit offsets.
3. One or more `_MASK` macros assign field masks for those same fields.
4. Repeated hardware instances, such as CRTC/DP DTO/pipe power-gating groups, are emitted as near-identical numbered groups.

Control flow in consuming driver code is external to this header. The visible constants are typically consumed by AMDGPU display register helper macros or direct bitfield operations to extract fields, set/clear enables, poll status bits, acknowledge interrupts, select clock sources, program DTO ratios, or manage power state transitions.

## State And Data Effects

The chunk defines no mutable state and performs no side effects by itself. Its state model is the hardware register state encoded by the constants:

- Clock and DTO fields control display clock selection, divider programming, phase/modulo ratios, resync enables, gate disables, soft resets, and performance-monitor selection.
- FBC fields encode compression enablement, compressed surface metadata, indirect LUT values, CSM/client region offsets, debug/status bits, and alpha/override behavior.
- Power-gating fields expose per-pipe, DSI, DCFEV, and DCPG interrupt status/control bits, including request, status, and mask/clear semantics.
- DMIF/MCIF/DCI/DCHUB fields encode memory-interface arbitration, VMID, tiling, request limits, outstanding counters, memory power request/status, clock gating, soft reset, DVMM faults/PTE requests, and aperture/base/top address state.
- WB/CNV/WBSCL fields encode writeback enable/configuration, color conversion, scaler coefficients and taps, dimensions, filter initialization, clamps, CRC test state, and backpressure counters.
- DMCU fields encode microcontroller run/reset/status, firmware and RAM access windows, event triggers, internal/static-screen interrupts, power-transition interrupts, vblank interrupt bits, and host/UC routing masks.

Several interrupt registers intentionally define `*_OCCURRED`, `*_CLEAR`, and sometimes `*_STATUS` fields on the same bit positions. That is a hardware access contract: read and write-one-to-clear semantics may share a mask, so consumers must use the specific macro matching the intended operation.

## Dependencies

This chunk depends on the rest of the DCE 12.0 register header set for meaning and safe use:

- Register address macros for the same register names are expected in companion headers, commonly `dce_12_0_d.h` or related ASIC register address files. This chunk only defines shifts and masks.
- Consumers usually depend on AMD display helper macros such as field get/set/read/write wrappers that combine register addresses with these `__SHIFT` and `_MASK` constants.
- The chunk assumes 32-bit register fields. Many full-width fields use `0xFFFFFFFFL`; multi-bit fields use masks such as `0x0000007FL`, `0xFFFF0000L`, or high-bit masks like `0x80000000L`.
- Functional interpretation depends on DCE 12.0 hardware documentation and surrounding AMDGPU display code. The header records bit layout, not policy or sequencing.
- Numbered groups assume hardware instance naming consistency across address definitions and driver tables, for example `CRTC0` through `CRTC5`, `PIPE0` through `PIPE7` for selected DMIF controls, and `VBLANK1` through `VBLANK6` in DMCU interrupt fields.

## Risks And Invariants

- The chunk boundaries split two macro groups. `DCE_VERSION` is missing its `__SHIFT` definitions in this chunk, and `DMCU_INTERRUPT_TO_UC_EN_MASK` is missing the `VBLANK6`/`STATIC_SCREEN6` shifts and all masks after line 4963.
- The macros are generated register ABI. Renaming, deduplicating, reformatting into enums, or changing suffixes can break large amounts of driver code that expects the exact preprocessor names.
- Shift/mask consistency is critical. A wrong shift with a correct mask, or vice versa, silently corrupts register programming.
- Repeated instance groups are easy to misread. `CRTC0`-`CRTC5`, `DP_DTO0`-`DP_DTO5`, `PIPE0`-`PIPE7`, and `VBLANK1`-`VBLANK6` use similar names but are not interchangeable.
- Some names encode inverted behavior, such as `*_GATE_DISABLE`, `*_PWR_REQ_DIS`, or `*_FORCE_*`. A set bit may disable a path rather than enable it.
- Full-width fields with `0xFFFFFFFFL` should be treated as data payload fields rather than booleans; callers must provide already-scaled or hardware-formatted values.
- Interrupt clear and occurred fields frequently share a bit. Using a clear mask during status polling, or writing an occurred/status bit as if it were a normal control field, can lose interrupts.
- The `L` suffix type is part of the historical generated C style. On typical Linux targets this is fine for 32-bit register masks, but consumers should still cast through the existing kernel register helpers rather than relying on ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- Lines before 2512 complete the `DCE_VERSION` group with `MAJOR_VERSION__SHIFT` and `MINOR_VERSION__SHIFT`.
- Lines after 4963 complete `DMCU_INTERRUPT_TO_UC_EN_MASK` with `VBLANK6_INT_TO_UC_EN`, `STATIC_SCREEN6_INT_TO_UC_EN`, and all matching `_MASK` definitions.
- Register address definitions for these groups are outside this file or outside this chunk; this slice alone cannot identify MMIO offsets.
- Include guards, license header, generation provenance, and any file-level comments are outside this range.
- Driver code that uses these masks and shifts, including sequencing for clock programming, power gating, FBC, writeback, DMIF/DCI/DCHUB, DVMM, and DMCU interrupts, is outside this header chunk.
- Any merged per-file report should combine this chunk with adjacent chunks before claiming complete coverage for `DCE_VERSION`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, or the whole DCE 12.0 register-mask namespace.
