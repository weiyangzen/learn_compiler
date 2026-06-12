# Chunk Research: chunk_f79960722d09_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 1-2452

## Scope

This chunk is the opening portion of an AMD DCN 3.0.2 generated register shift/mask header. It contains the license block, include guard start, and 2,164 `#define` constants covering 240 register names through the first part of `DMCU_INTERRUPT_STATUS`.

The file does not define executable code. Its API surface is a set of preprocessor constants named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are consumed by AMDGPU display code to pack, unpack, and modify memory-mapped display-controller register fields.

## APIs And Data Defined

The visible address blocks are:

- `dce_dc_mmhubbub_vga_dispdec` at line 25: legacy VGA memory, rendering, sequencer reset, mode, page, cache, interrupt/status, indexed VGA IO register, and D1-D6 VGA pipe-control field constants.
- `dce_dc_dccg_dccg_dispdec` at line 380: display clock generator controls, PHY pixel-clock resync, DP DTOs, DSCCLK/DPPCLK DTO parameters, reference/display/SOC/SYM clock gating, performance monitor controls, gate disable controls, OTG pixel-rate controls, audio DTOs, vsync counters, and PHY symbol-clock control fields.
- `dce_dc_dccg_dccg_dfs_dispdec` at line 1154: `DENTIST_DISPCLK_CNTL` fields for display-clock divider/change state.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` at line 1178 and `dcperfmon1` at line 1316: performance-counter selection, state, control, current value, high/low latch fields, and RBBM interface timeout/status fields.
- `dce_dc_dmu_dc_pg_dispdec` at line 1570: display power-gating domain config/status fields for domains 0-9 and 16-20, plus power-gating interrupt status/control fields.
- `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec` at line 1995: DMU-side `DC_PERFMON2` counter and value fields.
- `dce_dc_dmu_dmu_misc_dispdec` at line 2133: pipe disable, DMU clock, memory power, SMU interrupt, and deep-sleep force/allow fields.
- `dce_dc_dmu_dmcu_dispdec` at line 2188: DMCU control/status, firmware address/checksum fields, RAM access, ERAM/IRAM read-write controls, software/internal interrupt trigger/status, static-screen interrupt status/clear fields, and the first part of the main DMCU interrupt status register.

Representative register groups include `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MAIN_CONTROL`, `DP_DTO_DBUF_EN`, `DCCG_GATE_DISABLE_CNTL`, `OTG0_PIXEL_RATE_CNTL` through `OTG4_PIXEL_RATE_CNTL`, `DSCCLK_DTO_CTRL`, `DPPCLK_DTO_CTRL`, `DCCG_VSYNC_CNT_CTRL`, `DC_PERFMON[0-2]_*`, `RBBMIF_*`, `DOMAIN*_PG_*`, `DCPG_INTERRUPT_*`, `DMU_*`, and `DMCU_*`.

## Control Flow

There is no runtime control flow in this range. The only compile-time control is the include guard:

- `_dcn_3_0_2_SH_MASK_HEADER` is opened at lines 21-22.
- The matching `#endif` is outside this chunk because the full header continues to line 62,433.

Runtime behavior appears only in consumers outside this chunk. Typical display-driver register helpers use these constants to shift values into fields, mask fields out of register reads, or perform read-modify-write sequences against MMIO registers declared in sibling offset headers.

## State And Data Effects

This chunk mutates no state by itself. The constants describe hardware state surfaces:

- VGA compatibility state: page addresses, text/render modes, VGA cache behavior, pipe selection, interrupt status/clear bits, and indexed VGA data paths.
- Clocking state: DTO phase/modulo values, clock enable/gating, soft reset, DFS divider, PHY resync, pixel-rate source selection, and audio DTO selection.
- Performance-monitor state: counter selection, enable/clear/freeze controls, event selection, current values, and RBBM timeout reporting.
- Power-management state: per-domain power-gate config/status and interrupt clear/mask fields.
- DMU/DMCU state: microcontroller reset/enable/status, firmware memory ranges, RAM access paths, software/internal interrupt causes, static-screen interrupts, vblank interrupts, and DCPG power up/down interrupt reporting.

Several status and clear fields intentionally share bit positions and masks, for example `*_INT_OCCURRED` and `*_INT_CLEAR` aliases in `DCPG_INTERRUPT_STATUS`, `DMCU_SS_INTERRUPT_CNTL_STATUS`, and `DMCU_INTERRUPT_STATUS`. Consumers must treat these as hardware write-one-to-clear or status/clear aliases according to the register semantics, not as independent storage.

## Dependencies

This header depends on matching generated register address headers for the actual MMIO offsets. The constants here only provide bit positions and masks; they are not useful alone without register offset names and read/write helpers.

Likely consumers are AMDGPU DC/DCN display code that uses macro families such as register-field read/write helpers. Those consumers must pair each `_MASK` with the corresponding `_SHIFT` for the same `<REGISTER>__<FIELD>` name.

The values are hardware ABI data. They depend on the DCN 3.0.2 register specification and on the generator that emitted this file. The chunk also depends on the rest of this same header for additional address blocks and for the include guard close.

## Risks And Invariants

- Positional and textual accuracy are the main invariants. Any wrong hex value, shifted bit, renamed field, or mismatched `_SHIFT`/`_MASK` pair can make driver register programming target the wrong hardware bits.
- This is generated data. Manual formatting or deduplication is risky because repeated patterns across pipes, domains, and clocks are intentional hardware mappings.
- Some fields use identical masks for status and clear names. A simple duplicate detector could flag these incorrectly; they are meaningful aliases in interrupt registers.
- Many registers are pipe- or domain-indexed by name rather than by arrays, such as D1-D6 VGA controls, OTG0-OTG4 pixel-rate controls, power domains 0-9 and 16-20, and static-screen/vblank interrupt bits 1-6. Consumers must keep these name-based indexes aligned with the hardware instance being programmed.
- The include guard is opened but not closed in this chunk. Treating this range as a standalone header fragment would be syntactically incomplete.
- The chunk boundary cuts the `DMCU_INTERRUPT_STATUS` register definition before all masks are visible. In this range, `VBLANK3_INT_OCCURRED_MASK` is present at line 2452, but its clear-mask alias and the VBLANK4-VBLANK6 masks continue after the chunk.

## Unresolved Cross-Chunk References

- The remainder of `DMCU_INTERRUPT_STATUS` starts immediately after this range, followed by `DMCU_INTERRUPT_STATUS_1` and many later DCN 3.0.2 register blocks.
- The matching end of the include guard and any later address-block definitions are outside this chunk.
- The sibling register offset/address header for `dcn_3_0_2` is not visible here, so this chunk cannot confirm the numeric MMIO addresses associated with these field constants.
- The driver code that reads, writes, masks, clears interrupts, gates clocks, and controls DMCU/DMU state is outside this range.
- The generator source or hardware XML/register database used to produce this header is not visible, so the constants cannot be independently derived from this chunk alone.
