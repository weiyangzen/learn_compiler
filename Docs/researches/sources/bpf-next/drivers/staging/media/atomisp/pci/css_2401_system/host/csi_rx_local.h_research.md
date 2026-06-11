# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx_local.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx_local.h`
**Purpose:** local register-state struct definitions for CSI RX FE/BE blocks. **Key symbols:** `csi_rx_fe_ctrl_lane_t`, `csi_rx_fe_ctrl_state_t`, `csi_rx_be_ctrl_state_t`, register-count macros. **Deps/integration:** used by private helpers that snapshot or dump hardware state. **Risks/study notes:** this is diagnostic/state-capture scaffolding rather than configuration logic; array sizes must track the constants in `csi_rx.c`.
