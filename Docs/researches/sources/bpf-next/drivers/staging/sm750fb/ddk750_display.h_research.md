# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_display.h

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_display.h`
- Purpose: encodes display-routing and enable-state commands as packed bitfield constants consumed by `ddk750_set_logical_disp_out()`.
- Important symbols: `PNL_2_*`, `PRI_TP_*`, `SEC_TP_*`, `CRT_2_*`, `DAC_*`, `DPMS_*`, `enum disp_output`.
- Dependencies/integration: tightly coupled to `ddk750_display.c`; abstracts register choices into composable enum values such as `do_LCD1_PRI` and `do_CRT_SEC`.
- Risks/study notes: this is effectively a mini command DSL; the upper “usage” bits tell the implementation which lower bits are meaningful. Readers should decode the offset/mask scheme before changing outputs.
