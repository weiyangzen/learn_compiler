# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear3xx.h

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear3xx.h`
- Purpose: Shared SPEAr3xx header defining the primary PMX bit assignments and exporting the common pingroup/function objects plus the shared machdata instance.
- Important symbols/config: `PMX_*_MASK` defines the legacy single-register mux bit layout (`PMX_PWM_MASK` through `PMX_TIMER_0_1_MASK`); `SPEAR3XX_COMMON_PINGROUPS` and `SPEAR3XX_COMMON_FUNCTIONS` are convenience macros used by spear300/310/320 to splice the common objects into their own tables.
- Dependencies/integration: Includes `pinctrl-spear.h` for the core data types; variant `.c` files depend on the extern group/function declarations and on `spear3xx_machdata`.
- Risks/study notes: This header is small but structurally important: common-array macro order determines manifest order inside each variant’s group/function table, and the bit definitions must stay aligned with the shared register programming in `pinctrl-spear3xx.c`.
