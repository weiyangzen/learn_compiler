# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_stream_format.c

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_stream_format.c`
Purpose: converts `enum atomisp_input_format` to the number of bits per subpixel. `sh_css_stream_format_2_bits_per_subpixel()` is a pure mapping function with grouped cases for RGB, YUV, RAW, binary, and user-defined formats.

Integration role: used where input-format-derived bandwidth, packing, or formatter configuration needs a normalized bit depth. Risk/study note: unknown/default returns `0`, so callers must treat zero as error/unsupported rather than a valid bit depth.
