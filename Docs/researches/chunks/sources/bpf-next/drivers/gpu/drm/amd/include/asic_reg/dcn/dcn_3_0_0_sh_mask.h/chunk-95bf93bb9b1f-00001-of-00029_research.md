## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

Partial-view register bitfield header for DCN 3.0.0 display hardware. It defines only preprocessor constants, using the standard AMD pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, grouped by `addressBlock` comments. There is no executable logic here; its purpose is to let low-level driver code compose and extract MMIO register fields without hardcoding bit positions.

Important visible areas:
- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA/display-path control such as `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MODE_CONTROL`, `VGA_HDP_CONTROL`, cache control, per-pipe `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA status/interrupt registers, and VGA source selection. These macros describe how the driver enables VGA mode, routes it to display pipes, handles resets, and observes interrupt/status bits.
- `dce_dc_dccg_dccg_dispdec`: clock-generation and DTO programming. Visible families include PHY pixel-clock resync (`PHYPLLA...PHYPLLF_PIXCLK_RESYNC_CNTL`), DP DTO enable/phase/modulo registers (`DP_DTO*`), OTG pixel-rate control (`OTG*_PIXEL_RATE_CNTL`), DSC/DPP DTO parameters and enable controls, reference/display/soc/sym clock gating and delays, soft resets, VSYNC counters/latches, audio DTO source/phase/module selection, and gate-disable controls. This block is central to display clock tree bring-up and rate matching.
- `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL` exposes DISPCLK/DPPCLK divider and change-done toggles, so DFS clock changes likely hinge on these masks.
- `dc_perfmon` blocks 0/1/2: repeated perf counter/perf monitor register layouts (`PERFCOUNTER_CNTL`, `CNTL2`, `STATE`, `PERFMON_*`). The repetition suggests multiple independent monitoring instances sharing one ABI.
- `RBBMIF_*`: timeout, status, interrupt, and client-disable bitmaps for a display-side register bus interface, including 32-bit and extension masks for many clients.
- `dmu_dc_pg_dispdec`, `dmu_misc_dispdec`, `dmcu_dispdec`: power-gating domain config/status, interrupt control, DMU clock/memory power control, SMU interrupt plumbing, and DMCU firmware/RAM access controls. These macros support display microcontroller bring-up, firmware loading, and domain power sequencing.

Dependencies and integration role:
- This header depends only on the C preprocessor and include guards in the visible chunk.
- It is meant to be consumed by other driver code that performs register read/modify/write operations; this chunk provides field definitions but not register addresses or helper macros. Pairing with address/offset definitions is implied by the naming scheme, but those files are not shown here.
- Because the macros are hardware-ABI-facing, their numeric values are effectively part of the driver-to-silicon contract. Any mismatch would break register programming even though the code still compiles.

Risks:
- Extremely high copy/paste risk: many blocks are near-identical across pipes (`OTG0`..`OTG5`, `D1VGA`..`D6VGA`, perfmon0/1/2, domains 0..21). A single wrong shift or mask would silently target the wrong bit.
- The file uses untyped hex literals with `L`; consumers must still cast carefully when mixing with wider types or helper macros.
- Since this is a partial chunk of a generated-style header, edits should be treated as ABI-sensitive and ideally made from the generation source rather than by hand if such tooling exists.
- Some registers expose both status and clear semantics on the same bit positions (`*_INT_OCCURRED` and `*_INT_CLEAR`), so caller code must know whether a write is W1C or status-only; that behavior is not documented in this chunk.

Study notes:
- Read the file as a hardware map, not as algorithmic code. The `addressBlock` markers are the main structure.
- The recurring pattern is: enable bit, source select, optional double-buffer/update bit, status/error bit, then phase/modulo pairs for programmable clocks.
- For reverse-mapping usage sites, search for distinctive registers such as `DCCG_GATE_DISABLE_CNTL`, `DMCU_RAM_ACCESS_CTRL`, `VGA_SEQUENCER_RESET_CONTROL`, or `OTG0_PIXEL_RATE_CNTL`; those should lead to the driver code that programs clocks, power gating, VGA routing, or DMCU firmware access.
- Because the chunk ends mid-definition (`DMCU_INTERRUPT_STATUS`), treat this as incomplete coverage of the full header.
