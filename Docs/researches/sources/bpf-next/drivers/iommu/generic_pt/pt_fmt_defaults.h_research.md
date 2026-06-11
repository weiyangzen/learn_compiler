# Research: sources/bpf-next/drivers/iommu/generic_pt/pt_fmt_defaults.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/pt_fmt_defaults.h`
Purpose: default implementations for format hooks that a specific format does not override. Important defaults cover item size, page-size-to-level mapping, no-contiguous-page behavior, no-dirty-tracking behavior, OA/item conversions, max OA, system page-size presence, possible-size bitmaps, clearing entries, SW-bit helpers, and argument validation for leaf installs. Integration role: keeps per-format headers small by only requiring true hardware differences. Risks/study notes: behavior changes materially depending on which `pt_*` macros a format defines, so read this together with the format file to know whether a function is native or defaulted.
