# Chunk Research: chunk_cfa33e8ab37c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 1-2497

## Scope

This chunk is the beginning of a generated AMD DCN 3.0.1 register bitfield header. It contains the copyright/license preamble, include guard, and a long sequence of `#define` constants for register field shifts and masks. It does not implement functions or runtime control flow; its public surface is the C preprocessor symbol set used by AMD display code to build register tables and field-access helpers.

The visible address blocks cover HDA/Azalia audio controller and endpoint fields, legacy VGA/MMHUBBUB fields, DCCG clock-generation fields, DCCG and DMU perfmon fields, DC power-gating fields, DMU/DMCU control and memory-access fields, and the start of `DMCU_INTERRUPT_STATUS`. The requested range ends in the middle of the `DMCU_INTERRUPT_STATUS` mask definitions.

## APIs And Register Surface

- Header guard: `_dcn_3_0_1_SH_MASK_HEADER`.
- Every register field is exposed as paired macros named like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- HDA/Azalia controller fields include global capabilities/versioning, payload capabilities, global reset/flush/unsolicited-response control, wake/status bits, stream interrupt control/status for streams 0-15, stream synchronization, CORB/RIRB base addresses and pointers, immediate command/response interfaces, DMA position buffer base address, and wall-clock counters.
- HDA endpoint blocks expose immediate command output and input interface data/index masks.
- VGA/MMHUBBUB fields cover page-address registers, indexed VGA CRTC/SEQ/ATTR/DAC/GRPH registers, VGA render/mode/memory/cache controls, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA status/interrupt/clear registers, QoS, and source selection.
- DCCG fields define clock and DTO programming masks for PHYPLL pixel clocks, DP DTOs, DPPCLK/DSCCLK DTOs, DISPCLK frequency changes, GTC counters, millisecond/microsecond timebase dividers, perfmon controls, clock-gate disables, CGTT turn-on/off delays, SYMCLK clock enables/disables, audio DTO sources/phases/modules, vsync latch values, vsync counter control/interrupt bits, and soft-reset bits.
- DCCG DFS defines `DENTIST_DISPCLK_CNTL`, including DISPCLK/DPPCLK divider and change/done toggle fields.
- DC perfmon blocks 0, 1, and 2 define repeated counter-control, counter-state, perfmon-control, interrupt/ack, high/low counter-value, and read-selection masks.
- DMU power-gating fields include `DOMAIN0/1/2/3/4/5/6/7/16/17/18_PG_CONFIG` and status fields plus interrupt status/control registers for domains 0-21 and IP request control.
- DMU misc fields include pipe disable, DMCUB enable, DMU/DMCU/RBBMIF clock gating/status, DMCU ERAM/IRAM memory-power controls, and deep-sleep force controls.
- DMCU fields include microcontroller reset/enable/IRQ gating/status, firmware/program-counter/checksum address fields, ERAM/IRAM host access controls, ERAM/IRAM read/write data paths, event triggers, internal interrupt status, static-screen interrupt status/clear bits, and the first part of `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no executable control flow in this chunk. The only compile-time structure is:

1. The include guard opens at lines 21-22.
2. Generated comments partition the macro stream by hardware address block and register name.
3. Each register section emits all field `__SHIFT` macros and then all corresponding `_MASK` macros.
4. Repeated hardware instances are represented by repeated macro names with numeric suffixes or prefixes, such as stream 0-15, PHYPLL A-D, OTG0-3, DPPCLK0-5, DSCCLK0-2, DC perfmon 0-2, and power domains 0-21.

Runtime behavior is supplied by consumers that combine these symbols with register offsets and accessor macros. For example, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes this header and uses `FD_MASK(reg, field)` / `FD_SHIFT(reg, field)` expansion from `dmub_reg.h` to initialize DMUB register field tables.

## State And Data Effects

- This header does not allocate storage, declare structs, define functions, or mutate state.
- Its data effect is purely preprocessor-visible: it maps hardware register fields to literal bit positions and masks.
- Many masks cover full 32-bit register values (`0xFFFFFFFFL`), while narrower fields use byte/word/domain-specific masks.
- Some status and clear fields intentionally share the same bit position and mask, such as `DMCU_INTERRUPT_STATUS__ABM1_HG_READY_INT_OCCURRED` and `DMCU_INTERRUPT_STATUS__ABM1_HG_READY_INT_CLEAR`. Consumers must distinguish read/status semantics from write-one-to-clear semantics by register operation, not by different mask values.
- The range ends after `DMCU_INTERRUPT_STATUS__DCPG_IHC_DOMAIN1_POWER_UP_INT_CLEAR_MASK`; the remaining masks for the same register are outside this chunk.

## Dependencies

- Paired offset definitions from `dcn_3_0_1_offset.h` provide register addresses; this file only provides field shifts and masks.
- Consumer macros such as `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_reg.h` rely on this exact token-pasting naming convention.
- The only direct include found in the local AMD display tree is `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`, which includes both the offset header and this mask header before building `dmub_srv_dcn301_regs`.
- Broader AMD display modules may also consume these symbols indirectly through generated per-IP register lists and mask/shift structs.
- Semantic correctness depends on the ASIC register database/generator that produced this file, not on local logic in the header.

## Risks And Invariants

- The file is generated hardware ABI data. Manual edits can silently corrupt register programming while still compiling.
- Macro names are the API. Renaming a register, field, or suffix breaks token-pasted consumers even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. A wrong shift with a right mask, or the inverse, can make field packing/extraction corrupt adjacent hardware bits.
- Numeric suffixes encode hardware instances. Mixing `OTG0`/`OTG1`, `DPPCLK0`/`DPPCLK1`, `DOMAIN0`/`DOMAIN1`, or similar repeated groups can route control to the wrong display pipe, clock, or power domain.
- Several interrupt/status registers use the same bit for "occurred" and "clear" aliases. Generic code must respect hardware read/write semantics and avoid treating duplicate masks as duplicate bugs.
- Power, reset, and clock-gating fields are high-impact: incorrect masks in `DCCG_GATE_DISABLE_CNTL*`, `DCCG_SOFT_RESET`, `DMU_CLK_CNTL`, `DMCU_CTRL`, or domain power-gating registers could hang display hardware or prevent firmware interaction.
- The chunk boundary splits a register definition. Any merged analysis must combine lines after 2497 to get the complete `DMCU_INTERRUPT_STATUS` field set.

## Unresolved Cross-Chunk References

- The include guard closes near the end of the full 53,361-line header, far beyond this chunk.
- Lines after 2497 complete `DMCU_INTERRUPT_STATUS`, then continue into `DMCU_INTERRUPT_STATUS_1` and many later DCN 3.0.1 blocks not visible here.
- Address offsets, base-instance macros, and segment definitions are in companion headers such as `dcn_3_0_1_offset.h` and `vangogh_ip_offset.h`, not in this chunk.
- Consumers determine register-access behavior, locking, ordering, and write-one-to-clear handling outside this header.
- The hardware meaning of field values, beyond bit placement, is not encoded here; it must be inferred from AMD register specifications or from consumers that program these fields.
