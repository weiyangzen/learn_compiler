# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7734.c

Source group: `group-003054-b238ad969014`
Grouped report: `Docs/researches/groups/group-003054-b238ad969014_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7734.c`
- **Purpose:** SH7734 PFC description for a newer-generation Renesas pin controller. It uses a macro-heavy DSL to generate large GPIO banks and separates pad ownership (`GPSR`), function selection (`IPSR`), module selection (`MOD_SEL1/2`), and GPIO direction/data control.
- **Important symbols/configuration:** Macro layer is central: `CPU_ALL_GP`, `_GP_DATA`, `GP_INOUTSEL`, `GP_INDT`, and `GP_ALL(...)` generate `GP_0_0`..`GP_5_11` identifiers and tables. `pinmux_data[]` uses `PINMUX_DATA_GP_ALL`, `PINMUX_SINGLE`, `PINMUX_IPSR_GPSR`, and `PINMUX_IPSR_MSEL`. Register tables include `GPSR0-5`, `IPSR0-11`, `MOD_SEL1`, `MOD_SEL2`, `INOUTSEL0-5`, and `INDT0-5`. The exported descriptor also sets `unlock_reg = 0xFFFC0000`.
- **Dependencies:** Strongly coupled to `sh_pfc.h` metaprogramming and `cpu/sh7734.h`. The visible source mostly describes tables; the actual meaning of the DSL macros lives in the shared pinctrl framework.
- **Integration role:** This is the routing map for a very wide peripheral set: BSC/ATAPI, LCDC/DU, SCIF/HSCIF, SSI/audio, VIN/VI0/VI1, ET0/RMII, HSPI/QSPI/RSPI, SDHI/MMC/FLCTL, CAN, HIF, IEBUS, DMAC, IRQ, and timer channels. The generic driver uses it to unlock protected registers, switch GPSR ownership, program IPSR fields, and configure GPIO banks.
- **Risks:** Macro compression makes coverage broad but auditing harder than in the older flat tables. Correct behavior may require coordinated settings in GPSR, IPSR, and MOD_SEL simultaneously. The visible `pinmux_data[]` also shows the kind of copy/paste hazard this format invites, so exact mux entries should be cross-checked carefully before depending on them for board bring-up.
- **Study notes:** Read this one top-down: macro-generated GPIO namespace first, then `GPSR` pad/function ownership, then `IPSR` alternate choices, then `MOD_SEL*` global gates, and only after that `INOUTSEL`/`INDT`. It is the clearest example here of the newer Renesas PFC architecture.
