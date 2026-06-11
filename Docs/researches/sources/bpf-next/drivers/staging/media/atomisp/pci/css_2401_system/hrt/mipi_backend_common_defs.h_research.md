# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/mipi_backend_common_defs.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/mipi_backend_common_defs.h`
**Purpose:** common MIPI backend/CSS receiver format IDs, repeat patterns, compression fields, and packet bit definitions. **Key symbols:** `_HRT_CSS_RECEIVER_2400_DATA_FORMAT_ID_*`, `_FMT_TYPE_*`, repeat-pattern constants, compression-mode constants, and custom-decoding field docs. **Deps/integration:** shared hardware description used by backend/receiver logic and stream formatting code. **Risks/study notes:** large macro surface with duplicate semantic domains (MIPI IDs vs internal format types); a lot of logic depends on keeping these tables synchronized with external tooling/comments mention Tcl scripts.
