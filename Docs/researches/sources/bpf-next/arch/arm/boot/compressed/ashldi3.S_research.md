# Research: sources/bpf-next/arch/arm/boot/compressed/ashldi3.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/ashldi3.S`
- Purpose: exposes `__aeabi_llsl` for the decompressor by reusing the generic ARM implementation.
- Important symbols/config: just `#include "../../lib/ashldi3.S"`.
- Dependencies/integration: linked when 64-bit shift helpers are needed in the compressed binary.
- Risks/study notes: thin wrapper; semantics live in the shared ARM lib source, not here.
