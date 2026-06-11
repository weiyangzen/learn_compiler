# Research: sources/bpf-next/drivers/input/touchscreen/Makefile

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/touchscreen/Makefile`
- Purpose: maps touchscreen Kconfig symbols to object files and composite module compositions.
- Important symbols/config: composite definitions like `wm97xx-ts-y := wm97xx-core.o`, `goodix_ts-y := goodix.o goodix_fwupload.o`, `tsc2007-y := tsc2007_core.o`; many `obj-$(CONFIG_...) += ...` lines for concrete drivers.
- Dependencies/integration: mirrors `touchscreen/Kconfig`; transport/core split symbols are assembled here into final modules.
- Risks/study notes: build composition matters for modules with internal feature splits (`wm97xx-ts`, `goodix_ts`, `tsc2007`); otherwise this is straightforward build glue.
