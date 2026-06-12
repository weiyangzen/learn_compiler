# Chunk Research: chunk_d7b2ee6fe037_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 1-2467

## Scope

This chunk is the opening slice of the generated DCN 3.1.2 shift/mask header. It contains the AMD MIT-style license, opens the `_dcn_3_1_2_SH_MASK_HEADER` include guard, and then defines C preprocessor constants for hardware register bitfields.

The range is data-only preprocessor content. It contains no structs, functions, enums, inline helpers, storage definitions, or executable statements. Each register field is represented by a `__SHIFT` macro and usually a matching `_MASK` macro. Within this chunk there are 2,150 visible `#define` lines: the include guard, 1,076 field shift definitions, and 1,073 complete field mask definitions. The shift/mask count mismatch is expected for this chunk because it ends in the middle of `DMCU_PERFMON_INTERRUPT_STATUS3`.

Major address blocks visible in this range are:

- `dce_dc_hda_azcontroller_azdec`, `dce_dc_hda_azendpoint_azdec`, and `dce_dc_hda_azinputendpoint_azdec` for Azalia/HDA controller and endpoint command, response, DMA, CORB, RIRB, stream, interrupt, and wall-clock fields.
- `dce_dc_mmhubbub_vga_dispdec` for legacy VGA memory-page, CRTC, sequencer, graphics, attribute, DAC, and general status/control fields.
- `dce_dc_dccg_dccg_dfs_dispdec` and `dce_dc_dccg_dccg_dispdec` for display clock generation, DTO programming, pixel-rate control, clock gating, soft reset, symbol clocks, audio DTOs, VSYNC counters, and related performance controls.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec` for two repeated DC performance monitor register layouts.
- `dce_dc_dmu_dmcu_dispdec` for DMCU control/status, firmware addresses/checksums, RAM access, internal interrupts, static-screen interrupts, host/uC routing masks, scratch/communication registers, and the start of DMCU perfmon interrupt status fields.

## APIs And Data Defined

The public API is a generated set of macro names consumed by token-pasting register access code. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position of a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.

Important visible register families include:

- HDA/Azalia controller fields for global capabilities/control/status, stream interrupt enable/status bits for streams 0-15, stream synchronization, CORB/RIRB base pointers and DMA enables, immediate command interfaces, DMA position buffer addresses, and endpoint immediate command indexes.
- VGA fields for read/write page addresses, indexed CRTC/SEQ/GRPH data ports, DAC indexes/data, general mode/status bits, attribute data/index fields, and mirrored `_1` aliases for a second subset.
- DCCG fields for PHY PLL pixel-clock resync controls, DP/DTB/DSC/DPP/HDMI/audio DTO phase and modulo values, clock source selection, clock enable/disable controls, reference-clock and DPPCLK clock-gating delay fields, DISPCLK ramp/error controls, GTC and display-stream clock controls, VSYNC latch/counter/interrupt controls, and DCCG soft reset bits.
- DC perfmon fields for counter event selection, counted-value source/type, increment mode, hardware start/stop controls, interrupt enable/status/ack bits, per-counter state fields, high/low value reads, and control-selection fields. The perfmon0 and perfmon1 blocks repeat the same shape with different prefixes.
- DMCU fields for uC reset/enable/gating, firmware program-counter/start/end/ISR addresses, firmware checksum registers, ERAM/IRAM host access controls, software/internal interrupt triggering, internal interrupt status bits, static-screen interrupt status/clear bits, broad display/DCPG/VBLANK interrupt status and routing masks, master/slave mailbox byte fields, communication interrupt controls, and DMCU perfmon interrupt status bits.

These macros pair with the sibling offset header `dcn_3_1_2_offset.h`. The offset header identifies which MMIO register to access; this file identifies which bits inside that register are manipulated or decoded.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow indirectly through register helper macros and register tables in consuming C files.

The usual consuming flow is:

1. DCN 3.1 code includes `yellow_carp_offset.h`, `dcn/dcn_3_1_2_offset.h`, and this shift/mask header.
2. A register list or helper macro token-pastes a register/field symbol into these macro names.
3. Register helpers use the shift and mask values to read, write, update, or decode a bitfield in an MMIO register.
4. The hardware-visible result controls display clocking, audio command rings, interrupts, DMCU firmware control, perfmon counters, VGA compatibility paths, and related display state.

Because the file is only macro data, branch decisions and polling loops live outside this chunk. A wrong macro here can still redirect those external flows by setting, clearing, testing, or acknowledging the wrong hardware bit.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes by itself. Its constants describe hardware state layout.

State affected by consumers includes:

- HDA controller state such as command transport rings, response buffers, stream interrupts, DMA position buffers, and unsolicited-response enablement.
- Legacy VGA register state and aliases used by compatibility display paths.
- DCCG clock state including DISPCLK/DPPCLK/DSCCLK DTOs, DP DTOs, symbol clock controls, pixel-clock resync, root clock gates, and soft resets.
- DCCG and DC perfmon counter setup, run/stop behavior, interrupt status/acknowledge state, and high/low counter reads.
- DMCU execution and firmware state, including reset/enable bits, firmware address/checksum fields, ERAM/IRAM host access, uC/internal interrupt status, static-screen interrupts, DCPG and VBLANK routing, mailbox communication bytes, and perfmon interrupt aggregation.

Many status and clear fields intentionally share the same bit position and mask, for example `*_INT_OCCURRED` and `*_INT_CLEAR` or perfmon `*_INTERRUPT` and `*_INTERRUPT_CLEAR` definitions. Consumers must know whether a field is read-only status, write-one-to-clear, an enable bit, or a data field from the hardware specification and surrounding driver code.

## Dependencies

Visible direct in-tree consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes this header alongside `dcn_3_1_2_offset.h` for DCN31 resource construction.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, which includes this header for interrupt source/status programming.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, which includes this header and builds DMUB DCN31 register address tables with offset/base macros.

Other dependencies are implied by the generated register stack:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the corresponding `mm...` register offsets and `*_BASE_IDX` selectors.
- `yellow_carp_offset.h` supplies ASIC base-address information used with these DCN 3.1.2 registers.
- Register helper code such as `reg_helper.h`, `dmub_reg.h`, and DC/DAL MMIO read-modify-write helpers supply the operations that apply these masks and shifts.
- Hardware naming and layout are generated from AMD ASIC register descriptions; the generator/source database is not present in this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single incorrect shift or mask can make callers program a wrong bitfield while still compiling cleanly.
- Shift and mask macros must remain paired by exact token spelling. Token-pasting call sites depend on names like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Some fields intentionally alias the same bit for status and clear semantics. Automated duplicate-mask checks must not classify all aliases as errors.
- Several blocks are repeated by instance or unit number: HDA controller 0/1, OTG0-3 pixel-rate controls, DP/DTB DTO0-3, DSCCLK/DPPCLK channels, perfmon0/1, HUBP/DPP interrupt groups, and DMCU display-domain interrupts. Copy/paste or generator drift between instances would be hard to notice in compile tests.
- The header opens an include guard in this chunk, but the guard closes far later in the file. This range is not a standalone compilable header.
- This chunk ends before all masks for `DMCU_PERFMON_INTERRUPT_STATUS3` are visible, so chunk-local pair-count validation must account for the cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines after 2467 contain the remaining `DMCU_PERFMON_INTERRUPT_STATUS3` masks, starting with `DMCU_PERFMON_INTERRUPT_STATUS3__DPP6_PERFMON_COUNTER_INT_CLEAR_MASK` and `DPP7` masks, then `DMCU_PERFMON_INTERRUPT_STATUS4` and later register blocks.
- The closing `#endif` for `_dcn_3_1_2_SH_MASK_HEADER` is outside this chunk.
- Full file-level coverage is needed to verify that every shifted field in this header has a matching mask and that every register in `dcn_3_1_2_offset.h` has all expected field definitions.
- Field access semantics, polling behavior, and interrupt clear ordering are in consumers outside this generated header, especially DCN31 resource, IRQ, DCCG, DMUB/DMCU, audio, and perfmon code.
- Absolute MMIO addresses cannot be resolved from this chunk alone; they require `dcn_3_1_2_offset.h`, base-address headers, and the `BASE(...)`/register-helper machinery used by the callers.
