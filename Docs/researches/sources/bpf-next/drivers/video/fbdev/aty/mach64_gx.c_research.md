# Research: sources/bpf-next/drivers/video/fbdev/aty/mach64_gx.c

Source group: `group-003479-5f2b44d5023f`
Grouped report: `Docs/researches/groups/group-003479-5f2b44d5023f_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/mach64_gx.c`
- Purpose: DAC and PLL support for older non-integrated Mach64 GX/CX-era hardware and several external clock-chip/DAC variants.
- Important symbols/configuration: this file exports multiple DAC ops (`aty_dac_ibm514`, `aty_dac_ati68860b`, `aty_dac_att21c498`, `aty_dac_unsupported`) and PLL ops (`aty_pll_ibm514`, `aty_pll_ati18818_1`, `aty_pll_stg1703`, `aty_pll_ch8398`, `aty_pll_att20c408`, `aty_pll_unsupported`). Helpers like `aty_st_514()`, `aty_ICS2595_put1bit()`, and `aty_set_pll18818()` show the chip-specific serial programming sequences.
- Dependencies: selected by `aty_init()` in `atyfb_base.c` based on detected DAC/clock hardware. Depends on low-level DAC/CLOCK register access, reference-frequency constants, and `union aty_pll` variants.
- Integration role: provides the older-hardware alternative to `mach64_ct.c`. The base driver delegates pixel-clock synthesis and DAC mode programming through these ops during mode set.
- Risks: several PLL implementations preserve the requested `period_in_ps` more than they reconstruct exact hardware state; much of the logic is legacy, magic-number-heavy, and vendor-chip specific; unsupported fallbacks leave only minimal safe programming.
- Study notes: separate the file into two concerns: DAC setup routines versus PLL/clock-chip programming routines. The IBM514 path is the cleanest starting point; the 18818/1703/8398/20C408 blocks are serial-programming variants for different external chips.
