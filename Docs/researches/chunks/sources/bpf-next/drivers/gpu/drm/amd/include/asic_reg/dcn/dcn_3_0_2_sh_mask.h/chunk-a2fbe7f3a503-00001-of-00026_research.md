## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a register bitfield definition header for AMD DCN 3.0.2 display hardware. It contains no executable logic: it is compile-time metadata mapping register fields to `__SHIFT` and `MASK` constants, likely consumed by MMIO helper macros in the DRM AMD display stack. The visible content is heavily auto-generated in style and organized by hardware `addressBlock`.

Important visible symbol groups:
- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA path controls such as `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MODE_CONTROL`, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA interrupt/status registers, and palette/CRTC/SEQ/GRPH indexed register fields.
- `dce_dc_dccg_dccg_dispdec`: display clock generator controls including PHY PLL pixel clock resync (`PHYPLLA...PHYPLLE_PIXCLK_RESYNC_CNTL`), DP DTO enable/phase/modulo registers, DSCCLK/DPPCLK DTO parameters, OTG pixel-rate controls, refclk/dprefclk/dispclk/socclk gate and CGTT controls, symclk controls, audio DTO source and phase/module registers, VSYNC counter/latch controls, and `DCCG_SOFT_RESET`.
- `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL`, exposing DISPCLK/DPPCLK divider and change handshake bits.
- `dce_dc_dccg_dccg_dcperfmon*_dc_perfmon_dispdec` and `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: repeated perf-monitor register sets (`DC_PERFMON0/1/2_*`) for event selection, count mode, interrupt status, and high/low counter reads.
- `RBBMIF_*`: timeout, status, and client timeout-disable bitmaps for the register bus/block interface.
- `dce_dc_dmu_dc_pg_dispdec`: power-gating configuration/status for domains `0-9` and `16-20`, plus interrupt status/control for domain power transitions and `DC_IP_REQUEST_CNTL`.
- `dce_dc_dmu_dmu_misc_dispdec`: DMU misc clock, memory power, SMU interrupt, and deep-sleep override controls.
- `dce_dc_dmu_dmcu_dispdec`: DMCU microcontroller control/status, firmware address/checksum, IRAM/ERAM host access, software/internal interrupt trigger/status, static-screen interrupt bits, and a large interrupt status register. The chunk ends mid-definition, so this section is partial.

Dependencies and integration role:
- This header depends only on the C preprocessor.
- Its real dependency is semantic: driver code must pair these masks/shifts with the matching DCN 3.0.2 register address header and register-access helpers.
- It forms part of the ASIC-abstraction layer that lets higher-level display code program clocks, VGA compatibility, power gating, perf counters, and the DMCU without hardcoding bit positions inline.

Risks:
- Zero type safety: using the wrong `MASK`/`SHIFT` pair or wrong register family will still compile and can silently misprogram hardware.
- ASIC-version coupling is strict; a nearby but different DCN revision header could have similar names with incompatible layouts.
- The duplication across instances (`OTG0-4`, `DPPCLK0-5`, `DC_PERFMON0-2`, `D1-D6VGA_CONTROL`) makes copy/paste mistakes likely in callers.
- Since this chunk is partial and ends mid-macro block, any study or tooling built from it alone would be incomplete.

Study notes:
- Treat the file as generated register-schema output, not hand-authored logic.
- The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD_MASK` gives the raw field mask.
- The visible blocks show the display pipeline layering clearly: legacy VGA compatibility, DCCG clocking/DTOs, perf monitoring, DMU power-gating orchestration, and DMCU firmware/control surfaces.
