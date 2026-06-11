# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_timer_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_timer_global.h`
Project-local GP timer policy: aliases count-type values, selects timer `3`, and binds it to `HIVE_GP_TIMER_SP_DMEM_ERROR_IRQ`. It depends on `hive_isp_css_defs.h` and is more configuration than logic; study it as a hardcoded platform choice rather than a generic timer API.
