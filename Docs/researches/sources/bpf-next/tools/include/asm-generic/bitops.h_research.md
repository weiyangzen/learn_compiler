# Research: sources/bpf-next/tools/include/asm-generic/bitops.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops.h`
- Aggregates generic bitops pieces for tools builds. It pulls in `__ffs`, `__ffz`, `fls`, `__fls`, `fls64`, hweight, and atomic/non-atomic bit operations.
- Important dependency: it errors unless included via `<linux/bitops.h>`, preserving include discipline. This mirrors the kernel’s layered bitops structure in userspace.
- Study note: use this as the hub when following the bit-manipulation fallback stack.
