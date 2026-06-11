# Research: sources/bpf-next/arch/arm/boot/compressed/bswapsdi2.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/bswapsdi2.S`
- Purpose: exposes `__bswapsi2`/`__bswapdi2` for the decompressor via shared ARM library code.
- Important symbols/config: just `#include "../../lib/bswapsdi2.S"`.
- Dependencies/integration: linked when byte-swap helpers are required by compressed boot code.
- Risks/study notes: wrapper only.
