# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/ibuf_ctrl.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/ibuf_ctrl.c`
**Purpose:** exports the number of processes supported by each input-buffer controller instance. **Key symbols:** `N_IBUF_CTRL_PROCS`. **Deps/integration:** paired with `ibuf_ctrl_global.h`/local state definitions for sizing loops and configs. **Risks/study notes:** pure constant table; correctness matters because proc-indexed register banks depend on it.
