# Chunk Research: chunk_8baa441d23f1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 1-2453

## Scope

This chunk is the opening slice of a generated-style AMD DCN 2.1.0 register shift/mask header. It contains the license, include guard start, address-block comments, and 2,157 `#define` constants mapping hardware register fields to bit shifts and masks. There are no functions, structs, enums, storage objects, inline helpers, or executable statements in this range.

The visible API is entirely preprocessor metadata for display hardware register fields. Each register field is represented by paired macros named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk begins with VGA/MMHUBBUB display-decode fields, covers a large DCCG clock/control surface, continues through DCCG/DMU perfmon blocks, RBBMIF timeout fields, display power-gating fields, DMU miscellaneous fields, and the start of DMCU register/interrupt fields. The chunk ends in the middle of the `DMCU_INTERRUPT_TO_UC_EN_MASK` register definition, so the final register in this range is incomplete.

## APIs And Data Defined

The macros export bit positions and masks consumed by AMDGPU/DC register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, and field table builders. The file does not define register offsets; it must be paired with the matching DCN 2.1.0 offset header and register-descriptor tables.

Major visible register families:

- VGA/MMHUBBUB fields: `VGA_MEM_WRITE_PAGE_ADDR`, `VGA_MEM_READ_PAGE_ADDR`, `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MODE_CONTROL`, `VGA_MEMORY_BASE_ADDRESS`, `VGA_HDP_CONTROL`, `VGA_CACHE_CONTROL`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA status/interrupt/clear registers, `VGA_MAIN_CONTROL`, `VGA_TEST_CONTROL`, `VGA_QOS_CTRL`, and `VGA_SOURCE_SELECT`.
- DCCG main fields: PHYPLL A-E pixel-clock resync controls, DisplayPort DTO DBUF enables, DPREFCLK/REFCLK controls and CGTT delay fields, DCCG perfmon clock enables, deep-sleep DTO fields, GTC DTO/current fields, DSC/DPP clock DTO parameters, millisecond/microsecond time-base dividers, DISPCLK frequency-change control, global memory power request control, and DCCG gate-disable fields.
- DCCG output timing/clock fields: OTG0-OTG3 pixel-rate controls, DP DTO phase/modulo fields for DTO0-DTO3, OTG PHYPLL pixel-rate controls, DPPCLK DTO controls, DCCG vsync latch values for OTG0-OTG5, vsync counter control/interrupt fields, symbol-clock force-disable and clock-enable fields, DCCG soft reset fields, audio DTO source/phase/module fields, and test clock selection.
- DFS and perfmon fields: `DENTIST_DISPCLK_CNTL` plus complete `DC_PERFMON0` and `DC_PERFMON1` counter/control/value register fields under DCCG, and `DC_PERFMON2` fields under DMU.
- PLL reserved fields: `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41`, each exposing a full 32-bit reserved mask.
- RBBMIF fields: timeout delay/hold, timeout client status words, interrupt status/ack/mask, timeout-disable bits for clients 0-37, and status flags for state/read-timeout/FIFO/invalid-access reporting.
- DC power-gating fields: domain config/status fields for domains 0-7 and 16-18, interrupt status fields for domains 0-21, interrupt control fields for domains 0-21, and `DC_IP_REQUEST_CNTL`.
- DMU miscellaneous fields: pipe disable and DMCUB enable, DMU clock-gating/status, DMU memory power state/control for DMCU ERAM/IRAM, DMCU-SMU/static-screen interrupt fields, SMU interrupt control, and forced deep-sleep allowance.
- DMCU fields: microcontroller reset/enable/status, firmware and program-counter address registers, firmware checksum registers, ERAM/IRAM host access controls/data registers, event trigger fields, UC internal interrupt status, static-screen interrupt status/clear fields, DMCU interrupt status fields, DMCU interrupt status 1 fields, host interrupt-enable masks, and the beginning of interrupt-to-UC enable masks.

Repeated instance patterns are prominent. VGA display pipes are represented as `D1VGA_CONTROL` through `D6VGA_CONTROL`; OTG/DTO fields are replicated for OTG0-OTG5 and DTO0-DTO3; DPP and DSC clocks use numbered DTO fields; DCPG interrupt/control fields group domains across multiple 32-bit registers.

## Control Flow

There is no runtime control flow. The only preprocessor control flow visible is the opening include guard:

- `#ifndef _dcn_2_1_0_SH_MASK_HEADER`
- `#define _dcn_2_1_0_SH_MASK_HEADER`

There are no conditional feature branches inside this chunk. Runtime sequencing is imposed by consumers that include this header and use these macros while programming hardware registers.

The generated ordering follows hardware address blocks:

1. VGA/MMHUBBUB display decode fields.
2. DCCG display clock generator fields.
3. DCCG DFS, perfmon, and PLL-reserved fields.
4. DMU RBBMIF timeout/status fields.
5. DMU DC power-gating fields.
6. DMU perfmon and miscellaneous fields.
7. DMCU control, memory, interrupt, and interrupt-enable fields.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write MMIO, manipulate locks, poll status, or update driver objects.

The constants indirectly control hardware state when used by consumer code:

- VGA fields influence legacy VGA aperture paging, display blanking/sync behavior under sequencer reset, cache/page selection, status/interrupt handling, QoS, and source selection.
- DCCG fields influence display/reference/pixel/symbol clocks, DTO programming, clock gating, soft resets, deep-sleep clocks, GTC current counters, audio DTO generation, vsync latch/counter behavior, and perfmon selection.
- DCPG and DMU fields influence display power-domain requests, power-up/down interrupt reporting, DMU clock/memory power state, SMU interrupts, and DMCU firmware/host-memory access.
- DMCU fields influence the display microcontroller reset/enable state, firmware loading addresses/checksums, ERAM/IRAM access, microcontroller interrupt routing, static-screen events, vblank/range-timing update interrupts, and DCPG interrupt forwarding.

Because these macros encode low-level field layout, a wrong shift or mask can make otherwise correct register access code update the wrong bit, lose adjacent fields, fail to clear an interrupt, or poll the wrong status bit.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` is the expected companion offset header; this chunk supplies field positions/masks but not `mm<REGISTER>` offsets.
- DCN 2.1 display code includes this header directly, including `display/dmub/src/dmub_dcn21.c`, `display/dc/irq/dcn21/irq_service_dcn21.c`, `display/dc/resource/dcn21/dcn21_resource.c`, `display/dc/gpio/dcn21/hw_translate_dcn21.c`, and `display/dc/gpio/dcn21/hw_factory_dcn21.c`.
- Shared DCE/DMCU helper code refers to registers visible in this chunk, notably `DMCU_INTERRUPT_TO_UC_EN_MASK` through DMCU register tables and update calls in `display/dc/dce/dce_dmcu.c` and `display/dc/dce/dce_dmcu.h`.
- Older AMDGPU paths also use VGA field names such as `VGA_RENDER_CONTROL__VGA_VSTATUS_CNTL_MASK`, so the macro namespace is not purely local to DCN 2.1 display code.
- Register access helper macros depend on exact naming: the register name and field name are combined to locate `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The external hardware register database or ASIC specification is an implicit source of truth. This source chunk alone cannot prove the field values match silicon behavior.

## Risks And Invariants

- The main invariant is that every field has a correct shift/mask pair. A mask must cover the width implied by the hardware field and align with the matching shift.
- Some fields intentionally alias bits for status and clear semantics. Examples include interrupt status/clear pairs in DCCG vsync and DMCU interrupt registers where `*_OCCURRED`, `*_STATUS`, and `*_CLEAR` may share bit positions. Consumers must know whether a bit is read-only, write-one-to-clear, mask, or enable.
- Macro names are global after inclusion. Including incompatible ASIC-family shift/mask headers in one translation unit can cause duplicate names or wrong field layouts if the offset/header pairing is inconsistent.
- The header is highly repetitive. Generation or copy errors are hard to notice because many fields differ only by instance number, domain number, or direction such as power-up versus power-down.
- Clocking and reset fields are high impact. Incorrect DCCG gate-disable, soft-reset, DTO, DISPCLK frequency-change, or PHYPLL pixel-clock masks can cause display bring-up failures, bad link timing, hangs in polling code, or incorrect perfmon readings.
- Power and interrupt fields are stateful even though this header is not. Incorrect DCPG, DMU, or DMCU interrupt masks can leave interrupts stuck, fail to wake/power domains, or route events to the host or microcontroller incorrectly.
- Reserved PLL macro fields expose full 32-bit masks. Consumer code must still avoid interpreting reserved registers without hardware-specific guidance.
- The chunk begins at the start of the file, but it does not include the closing `#endif`; syntax validity of the full header depends on later chunks.

## Unresolved Cross-Chunk References

- The file-level include guard opened in this chunk is closed after line 2453.
- `DMCU_INTERRUPT_TO_UC_EN_MASK` is incomplete at the chunk boundary. This chunk includes only its shift macros through `DCPG_IHC_DOMAIN5_POWER_UP_INT_TO_UC_EN__SHIFT`; its remaining shift macros and mask macros are in the next chunk.
- Later chunks are needed for the rest of the DMCU interrupt-enable surface, any additional DCN 2.1.0 register blocks, and the final header termination.
- Offset definitions for all visible registers are outside this file, likely in the matching `dcn_2_1_0_offset.h` oversized file.
- Runtime register sequencing, delays, lock ordering, polling behavior, and firmware loading logic live in consumer C files and hardware documentation, not in this macro-only header slice.
