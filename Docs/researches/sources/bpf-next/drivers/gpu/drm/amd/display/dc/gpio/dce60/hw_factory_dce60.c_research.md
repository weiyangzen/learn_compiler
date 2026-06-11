# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_factory_dce60.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_factory_dce60.c`
Purpose: DCE6 factory backend for pre-SOC15 hardware using flat `mm*` register defines. Important symbols are the DCE6-specific `HPD_REG_LIST_DCE6`/`HPD_MASK_SH_LIST_DCE6`, shared DDC register-table expansion from `ddc_regs.h`, and the `funcs` table with no generic support. Integration is straightforward through `dal_hw_factory_dce60_init()`; study notes are that HPD numbering is 1..6 here, generic callbacks remain `NULL`, and the file assumes callers never ask for features whose register tables were not installed.
