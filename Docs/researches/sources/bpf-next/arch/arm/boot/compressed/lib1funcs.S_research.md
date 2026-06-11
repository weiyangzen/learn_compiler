# Research: sources/bpf-next/arch/arm/boot/compressed/lib1funcs.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/lib1funcs.S`
- Purpose: exposes ARM libgcc-like helpers such as `__aeabi_uidivmod` inside the compressed image.
- Important symbols/config: `#include "../../lib/lib1funcs.S"`.
- Dependencies/integration: linked because the decompressor is freestanding and cannot rely on the full kernel/libgcc environment.
- Risks/study notes: wrapper only.
