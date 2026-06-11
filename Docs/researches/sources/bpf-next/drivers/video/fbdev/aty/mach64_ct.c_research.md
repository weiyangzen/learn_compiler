# Research: sources/bpf-next/drivers/video/fbdev/aty/mach64_ct.c

Source group: `group-003479-5f2b44d5023f`
Grouped report: `Docs/researches/groups/group-003479-5f2b44d5023f_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/mach64_ct.c`
- Purpose: clock/PLL support for integrated Mach64 CT/VT/GT/LT-class chips, including DSP/FIFO tuning for display fetch.
- Important symbols/configuration: `aty_ld_pll_ct()`/`aty_st_pll_ct()` are the low-level indexed PLL accessors; `aty_valid_pll_ct()` computes VCLK feedback/post-dividers and ECP divider; `aty_dsp_gt()` computes `DSP_CONFIG` and `DSP_ON_OFF`; `aty_init_pll_ct()` derives memory-clock, xclk, fifo, latency, and PLL defaults from hardware state; `aty_set_pll_ct()` programs the live PLL/DSP registers; exported ops are `aty_dac_ct` and `aty_pll_ct`.
- Dependencies: tightly coupled to `atyfb_par`, `union aty_pll`, `struct pll_ct`, Mach64 PLL/DSP register fields, and feature flags like `GTB_DSP`, `FIFO_32`, `MAGIC_POSTDIV`, `SDRAM_MAGIC_PLL`, `XL_DLL`. LCD-aware scaling is conditionally integrated via `CONFIG_FB_ATY_GENERIC_LCD`.
- Integration role: selected by `aty_init()` for integrated chips and then used by the base driver for mode validation (`var_to_pll`), reporting (`pll_to_var`), save/restore (`get_pll`/`resume_pll`), and live programming (`set_pll`).
- Risks: clock math is hardware-specific and error-prone; incorrect DSP values can produce underflow/display instability rather than immediate failure; some behavior depends on BIOS-programmed defaults and memory type detection; `dummy()`-backed DAC op means CT-family DAC programming is intentionally minimal here.
- Study notes: read the block comment first, then map the runtime flow: `aty_init_pll_ct()` establishes baseline clocking, `aty_var_to_pll_ct()` computes per-mode VCLK/DSP, and `aty_set_pll_ct()` commits it. The `aty_postdividers[]` table and `pll_ext_cntl` handling are central.
