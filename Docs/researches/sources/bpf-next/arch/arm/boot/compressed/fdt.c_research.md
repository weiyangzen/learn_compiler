# Research: sources/bpf-next/arch/arm/boot/compressed/fdt.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/fdt.c`
- Purpose: reuses generic libfdt core logic inside the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt.c"`.
- Dependencies/integration: paired with `fdt_ro.c`, `fdt_rw.c`, and `fdt_wip.c` when FDT mutation or validation is needed during boot.
- Risks/study notes: wrapper only; behavior is inherited from shared libfdt code.
