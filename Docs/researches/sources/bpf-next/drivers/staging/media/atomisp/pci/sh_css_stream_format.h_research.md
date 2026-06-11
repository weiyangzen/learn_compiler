# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_stream_format.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_stream_format.h`
Purpose: declaration wrapper for `sh_css_stream_format_2_bits_per_subpixel()`. Dependency is only `<ia_css_stream_format.h>`.

Integration role: lightweight public entry point for format-to-bit-depth conversion. Study note: no extra validation contract is documented here; semantics come entirely from the `.c` switch.
