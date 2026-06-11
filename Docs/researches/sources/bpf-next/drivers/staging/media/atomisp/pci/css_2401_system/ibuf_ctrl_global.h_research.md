# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/ibuf_ctrl_global.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/ibuf_ctrl_global.h`
**Purpose:** global ibuf controller config structures and a few missing FSM bit definitions. **Key symbols:** `isp2401_ib_buffer_t`, `ibuf_ctrl_cfg_t`, `N_IBUF_CTRL_PROCS`, and controller-state bit masks. **Deps/integration:** translates higher-level capture-buffer planning into DMA, ibuffer, destination-buffer, and stream2mmio config fields. **Risks/study notes:** comments reveal gaps in original defs that are patched here; config correctness depends on matching multiple hardware blocks’ expectations simultaneously.
