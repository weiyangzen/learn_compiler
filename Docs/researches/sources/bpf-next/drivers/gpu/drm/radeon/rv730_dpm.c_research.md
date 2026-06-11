# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv730_dpm.c

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv730_dpm.c`
- Purpose: RV730/RV710-specific helpers for the broader RV7xx SMC-based DPM path.
- Important symbols: `rv730_populate_sclk_value()` and `rv730_populate_mclk_value()` serialize PLL settings into SMC structures; `rv730_read_clock_registers()` snapshots boot register values; `rv730_populate_smc_acpi_state()` and `rv730_populate_smc_initial_state()` build low-power/boot SMC states; `rv730_program_memory_timing_parameters()` writes MC timing slots; `rv730_start_dpm()`/`rv730_stop_dpm()` toggle runtime DPM; `rv730_program_dcodt()`/`rv730_get_odt_values()` handle memory ODT programming.
- Dependencies: uses `rv770_get_pi()` state, ATOM divider/SS helpers, `rv730d.h` register macros, and SMC structure layouts from the RV770 DPM code.
- Integration role: `rv770_dpm.c` dispatches here for `CHIP_RV730` and `CHIP_RV710` when it needs family-specific clock images or timing/ODT behavior.
- Risks: `rv730_populate_mclk_value()` appears to clear `mpll_ss2` but then writes `CLK_V(clk_v)` back into `mpll_ss`, which looks suspicious and could be a register-target typo. Several state-building routines assume the cached boot register snapshot is valid input for later synthesized states.
- Study notes: RV730 ACPI state explicitly bypasses and resets PLL paths rather than just lowering frequencies; memory timing programming stores per-state values into dedicated `_1/_2/_3` registers after temporarily asking ATOM to program timings.
