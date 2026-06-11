# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_trace.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_trace.h`
Defines the trace buffer wire format (`trace_item_t`, `trace_header_t`), fixed memory carve-up, command protocol, and pack/unpack macros for major/minor/value/tid encoded tracepoints. Dependencies are `type_support.h`, `sh_css_internal.h`, and `offsetof`; notable risks are that all `TRACE_ENABLE_*` flags are `0` here, `FIELD_MASK(width)` is shift-based, and `FIELD_FORMAT_MASK` appears derived from `FIELD_MAJOR_W_FMT_WIDTH` instead of `FIELD_FORMAT_WIDTH`.
