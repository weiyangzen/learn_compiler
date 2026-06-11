# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/csi_rx_global.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/csi_rx_global.h`
**Purpose:** global types/config contracts for CSI RX frontend/backend configuration. **Key symbols:** `csi_mipi_packet_type_t`, `csi_rx_backend_cfg_t`, `csi_rx_frontend_cfg_t`, and exported arrays describing LUT sizes/lane counts/SID widths. **Deps/integration:** feeds host-side CSI register code and any configuration logic for packet routing/format decode. **Risks/study notes:** the backend config packs decompression/custom-format knobs into a dense struct; consumers must understand MIPI data-type semantics exactly.
