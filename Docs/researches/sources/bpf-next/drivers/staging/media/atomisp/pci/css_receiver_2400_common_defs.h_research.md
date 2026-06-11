# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_receiver_2400_common_defs.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_receiver_2400_common_defs.h`
**Purpose:** alternate/common CSS receiver definition header for format IDs, repeat patterns, compression fields, packet fields, and custom decoding. **Key symbols:** mostly the same `_HRT_CSS_RECEIVER_2400_*` macros as `mipi_backend_common_defs.h`, plus `BE_CUST_*` custom-decoding layout with slightly different bit assignments/comments. **Deps/integration:** likely legacy/shared include for older receiver-side code separate from `css_2401_system/hrt`. **Risks/study notes:** visible duplication with `mipi_backend_common_defs.h` is the main concern; the two headers are similar but not identical in custom-decoding field layout/comments, so consumers must include the right one for the right hardware block.
