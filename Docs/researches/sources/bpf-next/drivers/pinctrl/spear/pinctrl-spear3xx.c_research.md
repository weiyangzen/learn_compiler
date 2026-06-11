# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear3xx.c

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear3xx.c`
- Purpose: Common SPEAr3xx pinctrl data shared by spear300/310/320. It defines the base pin list, reusable pingroups/functions for FirDA, I2C0, SSP, MII, GPIO0 pins, UART0, timer blocks, and the shared `spear3xx_machdata`.
- Important symbols/config: Every common function is a tiny table: pins, one `spear_muxreg` with `.reg = -1` and a `PMX_*` bitmask, one `spear_modemux` with `.modes = ~0`, then exported `struct spear_pingroup`/`struct spear_function`. `DEFINE_MUXREG`/`GPIO_PINGROUP` generate GPIO-side metadata for the common groups.
- Dependencies/integration: Depends on `pinctrl-spear3xx.h` for bit definitions and on the generic SPEAr core via `pinctrl-spear.h`. Variant drivers mutate `spear3xx_machdata` in probe to install their own group/function arrays and initialize actual register offsets with `pmx_init_addr()`.
- Risks/study notes: `.reg = -1` is intentional placeholder data that only becomes usable after the variant driver rebases addresses. This shared file is the source of `SPEAR3XX_COMMON_PINGROUPS/FUNCTIONS`, so any naming mismatch here propagates into all SPEAr3xx variants.
