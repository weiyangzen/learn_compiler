# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/mipi_backend_defs.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/mipi_backend_defs.h`
**Purpose:** backend-specific register definitions and streaming/LUT bit layouts building on the common MIPI backend defs. **Key symbols:** register indices/widths, custom decoding field positions, streaming interface bit macros, and LUT entry field macros. **Deps/integration:** directly consumed by backend register accessors and stream2mmio interface logic. **Risks/study notes:** heavy macro arithmetic means off-by-one mistakes would be hard to spot; some comments note temporary solutions and historical bit-position changes.
