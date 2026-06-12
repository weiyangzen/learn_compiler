# Chunk Research: chunk_32f8a0cacd23_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 1-2496

## Scope

This chunk is the opening slice of a generated AMD DCN 2.0 register shift/mask header. It contains the license, include guard `_dcn_2_0_0_SH_MASK_HEADER`, and 2,153 `#define` constants that describe bit shifts and masks for hardware register fields.

The chunk covers the beginning of the file through the first fields of `DMCU_UC_INTERNAL_INT_STATUS`. It is not a standalone C translation unit: the header guard is opened here and closes far later in the file, and the last register field family continues beyond the requested line range.

## APIs And Data Defined

- Public compile-time API: preprocessor symbols named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Constants are numeric register-field metadata only. They do not allocate storage, define functions, or declare C types.
- Values use hexadecimal integer literals, usually with an `L` suffix for masks. Full-register fields often use `0xFFFFFFFFL`; narrow fields use bit-position-specific masks such as `0x00000001L`.
- The visible address blocks are:
  - `dce_dc_mmhubbub_vga_dispdec`: VGA page addresses, render/sequencer/mode controls, VGA memory/cache/HDP controls, D1-D6 VGA pipe controls, VGA status/interrupts, legacy VGA indexed register windows, DAC registers, and source selection.
  - `dce_dc_dccg_dccg_dispdec`: display clock generator controls including PHYPLL pixel-clock resync, DP/DSC/DPP DTOs, reference clocks, clock gating, soft resets, perfmon clock enables, pixel-rate controls for OTG0-OTG5, audio DTOs, VSYNC counters, and test-clock selection.
  - `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL` divider/change-status fields for DISPCLK and DPPCLK.
  - `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec`: perf counter control, state, interrupt/status, and value readback macros for perfmon instances 0 and 1.
  - `dce_dc_dccg_dccg_pll_dispdec`: `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41`, all modeled as full-width reserved fields.
  - `dce_dc_dmu_rbbmif_dispdec`: RBBM interface timeout delay/status/interrupt/disable and status-flag fields.
  - `dce_dc_dmu_dc_pg_dispdec`: power-gating config/status for domains 0-11 and 16-21, domain power interrupt status/control banks, and `DC_IP_REQUEST_CNTL`.
  - `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: perfmon instance 2 control/state/value macros.
  - `dce_dc_dmu_dmu_misc_dispdec`: DC pipe disable, DMU clock/memory power, DMCU-SMU interrupt, SMU interrupt, and deep-sleep force allowance fields.
  - `dce_dc_dmu_dmcu_dispdec`: DMCU control/status, firmware address/checksum, RAM access, ERAM/IRAM read/write, event trigger, and the start of internal interrupt status fields.

## Control Flow

There is no runtime control flow in this range. The effective flow is compile-time inclusion:

1. A C source or another generated register header includes this file.
2. The include guard prevents repeated macro definition.
3. Driver code or generated helper macros combine each `__SHIFT` and `_MASK` value with register addresses from sibling headers to pack, mask, read, or update hardware register fields.

Any actual sequencing, polling, interrupt handling, power gating, clock programming, or DMCU firmware loading is implemented outside this header. This chunk only provides the bit layout consumed by that code.

## State And Data Effects

- The chunk has no direct mutable state and no side effects.
- The macros indirectly affect hardware state when callers use them to form MMIO read-modify-write values.
- The main state domains represented by the visible macros are VGA legacy display behavior, DCCG clock/source/gating/reset state, pixel-rate DTO state, perfmon counter state, RBBM timeout state, DMU power-gating state, SMU/DMCU interrupt state, and DMCU firmware/RAM access state.
- Several banks are patterned by instance number, such as `D1VGA_CONTROL` through `D6VGA_CONTROL`, `OTG0_PIXEL_RATE_CNTL` through `OTG5_PIXEL_RATE_CNTL`, `DPPCLK0_DTO_PARAM` through `DPPCLK5_DTO_PARAM`, and `DC_PERFMON0/1/2_*`. Consumers likely depend on these repeated layouts being identical except for instance prefixes.

## Dependencies

- Depends on the C preprocessor and inclusion from AMDGPU DCN display code.
- Expected to pair with sibling generated headers in the same ASIC register family, especially address-definition headers that provide register offsets and other `dcn_2_0_0` register metadata.
- Runtime users are likely AMDGPU DRM display/DCN modules that use local register access helper macros to apply `_MASK` and `__SHIFT` constants.
- The field meanings depend on AMD DCN 2.0 hardware specifications; no semantic enum values or field descriptions are defined in this chunk.

## Risks And Invariants

- This is generated hardware interface data. A single wrong shift or mask can silently program the wrong register bits.
- Shift/mask pairs must stay aligned: every `<REGISTER>__<FIELD>__SHIFT` should match the low bit of `<REGISTER>__<FIELD>_MASK`.
- Repeated instance families must remain structurally consistent. Copy/paste drift between OTG, DPPCLK, DSCCLK, domain power, or perfmon instances would cause instance-specific bugs that are hard to diagnose.
- Full-width masks such as `0xFFFFFFFFL` use a signed long literal suffix on some C ABIs; existing kernel macro usage likely expects this style, so mechanical type rewrites are risky.
- Some register fields are interrupt clear/ack bits, power gating controls, clock gates, or reset bits. Misuse by consumers can affect display stability, clocking, firmware execution, or interrupt delivery.
- The chunk boundary is not semantically complete: line 2496 stops after `DMCU_UC_INTERNAL_INT_STATUS__UC_INT_REAL_TIME_INTERRUPT__SHIFT`, before the visible register's masks and possible remaining fields.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- Address macros and register offsets are outside this file or outside this chunk; this report only covers field shifts and masks.
- The continuation of `DMCU_UC_INTERNAL_INT_STATUS` after line 2496 is unresolved here.
- Later chunks must cover the rest of the DMCU register block and all subsequent DCN 2.0 register field families.
- Driver call sites that consume these macros, including register helper APIs and any validation/tests for generated register tables, are outside this chunk.
