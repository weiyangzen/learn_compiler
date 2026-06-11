# Research: sources/bpf-next/arch/arm/boot/compressed/fdt_ro.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/fdt_ro.c`
- Purpose: imports read-only libfdt helpers for the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt_ro.c"`.
- Dependencies/integration: supports DT inspection in `fdt_check_mem_start.c` and `atags_to_fdt.c`.
- Risks/study notes: wrapper only.
