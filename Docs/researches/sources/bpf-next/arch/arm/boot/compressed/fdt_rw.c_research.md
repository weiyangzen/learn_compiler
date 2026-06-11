# Research: sources/bpf-next/arch/arm/boot/compressed/fdt_rw.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/fdt_rw.c`
- Purpose: imports read-write libfdt helpers for the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt_rw.c"`.
- Dependencies/integration: needed for `fdt_open_into()` and property/node mutation in `atags_to_fdt.c`.
- Risks/study notes: wrapper only.
