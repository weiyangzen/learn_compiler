# Chunk Research: chunk_2f774ae6487f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 1-2408

## Scope

This chunk is the opening slice of the generated DCN 3.0.3 register shift/mask header. It starts with the MIT license, opens the `_dcn_3_0_3_SH_MASK_HEADER` include guard, and defines bitfield `__SHIFT` and `_MASK` constants for early display-core registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, executable statements, or runtime storage. Its public surface is a token-pasting contract consumed by AMD display register helpers: for a register field named `REG__FIELD`, the file provides `REG__FIELD__SHIFT` and `REG__FIELD_MASK` values.

The visible address blocks cover:

- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA memory/page/render/control/status/interrupt fields, indexed VGA register aliases, DAC aliases, D1-D6 VGA control, and source select.
- `dce_dc_dccg_dccg_dispdec`: DCCG clocking, DTO, refclock, perfmon, gate-disable, pixel-rate, SYMCLK, soft-reset, audio DTO, VSYNC latch/counter, and PHY symbol-clock control fields.
- `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL` field definitions.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: DC perfmon0 and perfmon1 counter/control/status fields.
- `dce_dc_dmu_dmu_misc_dispdec`: DMU clock, memory-power, SMU interrupt, and force/deep-sleep allowance fields.
- `dce_dc_dmu_dmcu_dispdec`: DMCU control/status, firmware/RAM access, event/internal interrupt, host/UC interrupt masks, XIRQ selection, scratch, communication mailbox, perfmon interrupt, DPRX interrupt, and continued interrupt routing/count fields.

The chunk ends inside the DMCU block after the `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONT2` masks for `DCIO_DPCS_TXA` through `DCIO_DPCS_TXG`. The following `DMCU_INTERRUPT_STATUS_2` register begins at line 2420, outside this requested range.

## APIs And Data Defined

- The API is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 2,176 `#define` lines: the include guard plus 1,089 visible shift defines and 1,086 visible mask defines. The shift/mask counts need not match one-to-one because some status/clear semantic fields share the same bit position and mask.
- Shift values are bit positions such as `0x0`, `0x10`, or `0x1f`.
- Mask values are register-width bit masks with an `L` suffix, such as `0x00000001L`, `0x03FF0000L`, or `0xFFFFFFFFL`.
- Register field names encode both hardware block and semantic role. Examples include `VGA_RENDER_CONTROL__VGA_BLINK_RATE`, `DCCG_GATE_DISABLE_CNTL__SYMCLKA_FE_GATE_DISABLE`, `DPPCLK_DTO_CTRL__DPPCLK0_DTO_ENABLE`, `DC_PERFMON0_PERFCOUNTER_CNTL__DC_PERFMON0_PERFCOUNTER_EN`, `DMCU_CTRL__DMCU_ENABLE`, and `DMCU_DPRX_INTERRUPT_STATUS1__DPRX_AUX_P0_AUX_INT_OCCURRED`.
- Some fields intentionally define multiple semantic names for the same bit. For example, many DMCU interrupt status registers expose both `*_OCCURRED` and `*_CLEAR` shift/mask constants at the same bit, reflecting read-status and write-clear usage of the same hardware bit.
- The header does not define register offsets. It must be paired with `dcn_3_0_3_offset.h`, which provides `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` constants.

Major visible field families include:

- VGA memory/render/control: page address selection, linear/aperture modes, sequencer reset behavior, VGA cache/HDP controls, VGA interrupt status/mask/clear, D1-D6 VGA pipe controls, and VGA source selection.
- DCCG clock controls: pixel clock resync, DP DTO DBUF enables, refclock selection/enables, DISPCLK frequency-change controls, global/test gate-disable controls, SYMCLK/DPPCLK/DSCCLK DTO controls, audio DTO sources and phase/module registers, VSYNC counter controls and interrupts, and forced PHY symbol clocks.
- Performance counters: repeated `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, current value, high, and low fields for perfmon0 and perfmon1.
- DMU/DMCU firmware and mailbox fields: DMCU enable/reset/IRAM controls, firmware start/end/ISR addresses, checksum fields, ERAM/IRAM access controls, master/slave communication data and command/status fields, scratch registers, and microcontroller clock gating.
- DMCU interrupt routing: interrupt status, host-enable masks, UC-enable masks, XIRQ selection, perfmon interrupt status/enables, DPRX interrupt status/enables/XIRQ selection, continued VSYNC/ABM interrupt bits, and DPCS TX XIRQ selection bits at the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow indirectly through compile-time macro expansion in register-access code.

The normal consuming flow is:

1. A DCN 3.0.3 implementation file includes `sienna_cichlid_ip_offset.h`, `dcn_3_0_3_offset.h`, and this `dcn_3_0_3_sh_mask.h`.
2. Register-list macros name registers and fields symbolically.
3. Helper macros paste tokens into this header's constants. Examples include `FD_SHIFT(reg, field)` expanding to `reg__field__SHIFT`, `FD_MASK(reg, field)` expanding to `reg__field_MASK`, and DC register-table macros such as `DCCG_SF(...)`/`DCCG_SFI(...)`.
4. Runtime code calls register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or `REG_WAIT`, which use stored shift/mask tables to encode or decode MMIO bitfields.

The chunk therefore determines how consumers manipulate individual bits of hardware registers, but it does not itself decide when those writes or reads happen.

## State And Data Effects

- The chunk has no mutable software state.
- Its constants are compile-time data used to build per-ASIC register mask/shift tables.
- Consumer state affected by these constants includes VGA routing/state, display and PHY clock programming, clock-gating controls, pixel-rate and DTO programming, performance monitor setup, DMU/DMCU firmware control, DMCU RAM access, microcontroller mailbox commands, interrupt routing, and interrupt acknowledge/write-clear behavior.
- Incorrect shift or mask values can make an otherwise correct register write alter the wrong bitfield, leave stale bits in place, or fail to clear/enable an interrupt.
- Several fields are write-clear or enable-mask fields. Consumers must use the right semantic constant even when the bit position matches a related status field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c` includes this header and uses `FD_MASK`/`FD_SHIFT` to populate `dmub_srv_dcn303_regs` field tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` includes this header as the DCN 3.0.3 resource implementation's register field source.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c` includes this header for IRQ table masks and acknowledge masks, though many specific IRQ fields used there appear later in the file outside this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn303/dcn303_dccg.h` defines DCN 3.0.3 DCCG register/mask-shift lists that depend on DCCG fields visible in this chunk, including `DPPCLK_DTO_CTRL`, `DPPCLK0_DTO_PARAM`, `REFCLK_CNTL`, `DISPCLK_FREQ_CHANGE_CNTL`, and `OTG0/1_PIXEL_RATE_CNTL`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_reg.h` defines the token-pasting `FD_SHIFT` and `FD_MASK` conventions that require these exact macro names.
- `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h` defines the `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT` helper family that consumes shift/mask tables derived from headers like this one.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`, is required to resolve register addresses. This header only defines field positions and masks.

## Risks And Invariants

- The strongest invariant is exact ASIC register-map fidelity. These values should be treated as generated hardware contract data, not hand-maintained logic.
- Macro names are part of the ABI between generated headers and display code. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks token-pasting consumers even if the numeric value is unchanged.
- Shift and mask constants must remain synchronized. A correct shift with a stale mask, or vice versa, can corrupt adjacent fields during read-modify-write operations.
- Same-bit status/clear aliases are intentional in DMCU interrupt registers. Tools that flag duplicate masks or shifts need to understand write-clear hardware semantics.
- Field widths are encoded only by the mask. Callers must still clamp or validate field values before packing them; oversized values can be truncated into the masked field by helper code.
- The include guard opens here but closes at the end of the full 35,366-line file. This chunk is not a standalone compilable header.
- Generated formatting is regular and token-oriented. Reflowing names, removing suffixes, or changing numeric suffix spelling can create compile-time failures across many display modules.

## Unresolved Cross-Chunk References

- The line range ends before `DMCU_INTERRUPT_STATUS_2`, `DMCU_INTERRUPT_TO_UC_EN_MASK_2`, and the following DMU/IHC interrupt status blocks. The DPCS TX XIRQ selection fields at lines 2405-2408 should be interpreted with those next interrupt status/enable definitions.
- Later chunks contain DMCUB, writeback/MMHUBBUB, audio, HUBP, DPP, OTG/OPTC, AUX/HPD, and other register fields that are not visible here.
- The closing `#endif` is outside this chunk.
- Register offsets and base segment indexes are outside this chunk in `dcn_3_0_3_offset.h`; absolute MMIO addresses cannot be verified from this shift/mask slice alone.
- Runtime users of many visible DMCU fields are not all visible in the small consumer sample inspected here, partly because DCN 3.0.3 has `disable_dmcu = true` in its resource defaults and also uses DMUB-oriented paths.
- The generator or upstream register database that produced these values is not present in this chunk, so the authoritative source for bit assignments, reserved gaps, and alias rationale remains external.
