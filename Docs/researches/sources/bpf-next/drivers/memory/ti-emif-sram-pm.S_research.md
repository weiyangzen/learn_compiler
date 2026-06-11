# Research: sources/bpf-next/drivers/memory/ti-emif-sram-pm.S

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/ti-emif-sram-pm.S`
- Purpose: SRAM-resident ARMv7 suspend/resume routines for TI EMIF, used when normal DDR-backed execution is unsafe.
- Important symbols: entry points `ti_emif_save_context`, `ti_emif_restore_context`, `ti_emif_run_hw_leveling`, `ti_emif_enter_sr`, `ti_emif_exit_sr`, `ti_emif_abort_sr`; blob symbols `ti_emif_pm_sram_data` and `ti_emif_sram_sz`; offsets come from `ti-emif-asm-offsets.h`.
- Dependencies: ARM assembly environment, `emif.h` register offsets/bit definitions, and the C-side copied `ti_emif_pm_data` layout.
- Integration role: performs raw EMIF register save/restore, self-refresh entry/exit, and DDR3 hardware leveling entirely from SRAM, with explicit virtual-vs-physical address usage depending on suspend or resume phase.
- Risks: ABI coupling to `ti_emif_pm_data` offsets is strict; loops waiting on EMIF ready bits have no timeout; AM43-specific register save/restore path is conditional on `EMIF_SRAM_AM43_REG_LAYOUT`, so mismatched config data would corrupt state handling.
- Study notes: this is binary-tooling-relevant code: symbol offsets and blob size are consumed by the C driver, so any assembly layout change affects runtime copying logic.
