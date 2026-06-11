# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx.c`
**Purpose:** provides the concrete per-instance CSI RX capacity tables declared globally. **Key symbols:** `N_SHORT_PACKET_LUT_ENTRIES`, `N_LONG_PACKET_LUT_ENTRIES`, `N_CSI_RX_FE_CTRL_DLANES`, `N_CSI_RX_BE_SID_WIDTH`. **Deps/integration:** consumed by CSI state dump/get helpers and likely configuration loops. **Risks/study notes:** values are platform constants; any mismatch with hardware documentation would silently skew register iteration bounds.
